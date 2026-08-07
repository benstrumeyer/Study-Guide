# Choosing What to Count Against
> A rate limit is only as good as the key it counts — pick the wrong one and the limiter enforces nothing you actually care about.

**Tier:** 4/10 - The Key | **Lesson handle:** `choosing-the-key`

## Intuition

Every rate limiter answers two questions: "how many, in how long" and "how many of *what*." Lessons 2 and 3 covered the first — windows, buckets, refill rates. This lesson is entirely about the second, and it's the one teams skip past because it feels like a footnote. It isn't. The counting key is the identity the whole system organizes around, and if that identity is wrong, the algorithm underneath it doesn't matter.

Think of it like a bouncer at a club who's told "no more than 3 entries per identity per hour." If the bouncer checks *shoe color* as the identity, one person can walk in 40 times by changing shoes, while a family of five in matching sneakers gets turned away as "one person." The counting rule (3 per hour) was fine. The identity was garbage. Rate limiting keys are exactly this: you're choosing what counts as "one requester," and that choice determines who you actually protect against and who you accidentally punish.

There is no universally correct key. Per-IP, per-user, per-API-key, and per-tenant are four different bets about what a "requester" is, and each bet fails against a different kind of adversary. The skill isn't memorizing the four — it's mapping *threat to key* deliberately, the same way a security engineer picks a control based on what it actually stops.

## What's actually happening

A rate limiter needs to bucket incoming requests into groups, then apply the algorithm (fixed window, token bucket, whatever) *per group*. The key is the function that computes group membership from a request. Formally: `key = f(request)`, and every request with the same key shares one counter.

That means the key determines two things at once:

1. **The granularity of fairness** — how finely you're slicing "who gets their own budget."
2. **The cost of evasion** — how easy it is for an attacker to get a *new* key and start over with a fresh budget.

Those two things are usually in tension. A coarse key (say, "the whole internet is one bucket") is impossible to evade but protects nobody individually. A fine key (say, "per unique request body hash") is trivially evaded but perfectly fair when it works. Real systems live in the middle, and the four common keys sit at different points on that spectrum.

### Per-IP

The oldest and crudest key. Every request carries a source IP (or the `X-Forwarded-For` header if you're behind a proxy), so it's free to compute and requires no authentication.

**What it stops:** unauthenticated, single-machine abuse — a script kiddie hammering a login endpoint from one laptop, a misconfigured cron job retrying too fast.

**How it fails:**
- **NAT and shared IPs punish innocents.** A university, a corporate office, or a mobile carrier's CGNAT can put thousands of real users behind one public IP. Rate limit that IP and you've rate limited the whole building.
- **Residential proxies and botnets defeat it trivially.** An attacker with a few dollars can rotate through thousands of IPs, making per-IP limits nearly free to evade at scale.
- **IPv6 makes "one IP" ambiguous.** A single device can have a huge block of IPv6 addresses; do you key on the /64, the /56, or the full address? Get it wrong and you've built a limiter with a null effect.
- **`X-Forwarded-For` is attacker-controlled** unless you strip and re-set it at a trusted edge. If your app trusts a client-supplied IP header, an attacker just sends a different one on every request.

Per-IP is a floor, not a strategy. It's cheap insurance against the least sophisticated abuse and nothing more.

### Per-user

Keyed on an authenticated identity — a session token or user ID after login. This is a meaningfully stronger identity than an IP because it survived an authentication check.

**What it stops:** one logged-in account hammering the API, regardless of how many IPs or devices it's coming from.

**How it fails:**
- **It only exists after login.** Anything pre-auth — the login endpoint itself, signup, password reset — has no user identity yet, so per-user limiting can't protect the exact endpoints attackers hit first. You need a different key (usually per-IP) layered underneath for those.
- **Account creation is cheap for the attacker.** If signup isn't itself protected, an attacker just mints new accounts to get new per-user budgets — the identity is only as strong as the barrier to obtaining it.
- **Compromised or shared credentials blur the identity.** A stolen API session used by a botnet still looks like "one user" to the limiter, so per-user limiting doesn't distinguish the legitimate owner's traffic from the attacker's.

Per-user is the right key once you're inside an authenticated boundary and want to stop one account from monopolizing shared resources — but it does nothing for the unauthenticated surface of your system.

### Per-API-key

Common in B2B and platform APIs: every integration gets an issued key, and the limiter counts against that key rather than the underlying user or IP.

**What it stops:** one integration or client application from overwhelming the API, and — critically — it lets you tie the *limit itself* to something you control the issuance of (see Lesson 7 on quotas).

**How it fails:**
- **Key leakage turns "one client" into "everyone who found the key."** If a key ends up in a public GitHub repo or a mobile app's decompiled binary, every downstream copy shares one budget — and a leaked key is now a denial-of-service vector against its rightful owner.
- **One key can front thousands of end-users.** If a SaaS company builds on top of your API with a single backend key, that key represents an entire customer base making requests through one server. Rate limit the key too tightly and you throttle every one of their users; too loosely and a bug in *their* code can blow through what you thought was a safe ceiling.
- **Key rotation resets the counter** — if rotation isn't handled deliberately, an attacker (or a legitimate client automating rotation) can get a clean budget on demand.

Per-API-key is a *business* identity as much as a technical one — it maps cleanly onto "this is one paying integration," which is exactly why it pairs so naturally with quotas and plan tiers later in this ladder.

### Per-tenant

In multi-tenant systems (most B2B SaaS), the tenant — the customer organization — is often the identity that actually matters, distinct from any individual user, IP, or key underneath it. A tenant might have 200 employees, using dozens of IPs, dozens of sessions, and several API keys, all logically "one customer."

**What it stops:** the thing per-user and per-API-key both miss in a multi-tenant system — one customer's *aggregate* load (across all their users, keys, and integrations) from starving every other customer on a shared backend. This is the key that makes fairness between customers possible at all.

**How it fails:**
- **Requires a tenant to be resolvable from the request**, which is nontrivial when a single request could plausibly belong to multiple scoping levels (org, sub-team, project). Get the resolution wrong and requests get mis-attributed.
- **A large tenant's normal traffic can look identical to a small tenant's abuse.** A 5,000-seat enterprise customer's Tuesday-morning traffic spike may be larger in absolute terms than a malicious actor's attack against a small tenant — the key alone doesn't distinguish legitimate scale from abuse (that's Lesson 9).
- **Internal fan-out multiplies invisibly.** One tenant request can trigger many downstream service calls; if those downstream calls also get keyed per-tenant, a single user click can consume a disproportionate slice of that tenant's own budget without them realizing why.

Per-tenant is the key that exists to protect *customers from each other*, not to protect the system from a single bad actor — that distinction is why Lesson 9 (Fairness, Bursts, and Abuse) leans on it so heavily.

### They compose — they don't compete

None of these four keys is "the answer." Production systems layer them, because each one closes a gap the others leave open.

```mermaid
flowchart TD
    A[Incoming request] --> B{Authenticated?}
    B -- No --> C[Key: per-IP]
    B -- Yes, has API key --> D[Key: per-API-key]
    B -- Yes, session/user --> E[Key: per-user]
    D --> F{Multi-tenant system?}
    E --> F
    F -- Yes --> G[Also key: per-tenant]
    F -- No --> H[Per-user/per-key limit is final]
    C --> I[Also protects login/signup endpoints]
```

**A single request is usually checked against more than one key at once — each key closes a gap the others leave open.**

A login endpoint gets per-IP limiting because there's no user yet. Once authenticated, the same request also gets checked per-user. If that user's request goes through an API integration, it's also checked per-API-key. And if the whole system is multi-tenant, it's *also* checked per-tenant, so one customer's spike can't starve another customer even if every individual user and key within it is behaving reasonably. These aren't redundant — they're independent controls against independent threats, evaluated in the same request path.

> **Common misconception:** "We rate limit per-user, so we're covered." Per-user limiting protects nothing before authentication succeeds, and protects nothing between one tenant and another. It's one layer, not the whole strategy — the login endpoint that per-user limiting can't touch is usually the first thing attackers hit.

## The workflow (copy this)

Use this each time you're deciding what to key a new limiter on. It's a threat-first process, not a menu.

1. **Name the specific threat you're defending against.** Not "abuse" in general — something concrete: "credential stuffing against login," "one noisy customer starving shared infra," "a leaked API key being resold." Vague threats produce vague keys.
2. **Ask: at the point this request hits the limiter, what identity is actually known?** Pre-auth, you only have network-level facts (IP, TLS fingerprint, maybe a device cookie). Post-auth, you have user/session. If it's a platform API, you have the API key. If it's multi-tenant, you (should) have a tenant ID resolvable from the auth context.
3. **Match the threat to the identity that the attacker cannot cheaply obtain more of.** This is the real test. Can the attacker get a new IP for less effort than a new account? A new account for less effort than a new API key? Choose the key that costs the attacker the most to rotate, within what's actually available at that point in the request.
4. **Check what the key does to a legitimate large actor.** Would a real enterprise customer, a real NAT'd office, or a real high-volume integration get unfairly throttled by this key? If yes, either the key is wrong or it needs a per-tenant/per-key ceiling *above* the raw count (previewed here, detailed in Lesson 9).
5. **Decide if you need more than one key on this endpoint.** Endpoints that transition from unauthenticated to authenticated (login, signup, password reset, OAuth callbacks) almost always need at least two: one for the pre-auth network identity, one for the resulting account.
6. **Write down the key choice and the threat it answers, next to the limiter config.** This is the artifact below — it's cheap to write and it's the thing that stops the next engineer from "simplifying" your layered limits into one they don't understand the purpose of.

## Produce the artifact

Write a short **key-selection table** for one real endpoint in a system you know (or a hypothetical one, if this is purely a learning exercise). This is the artifact you'd actually hand to a teammate or leave in a design doc.

| Endpoint | Threat being defended against | Key(s) used | Why this key beats the alternatives | Known evasion / failure mode |
|---|---|---|---|---|
| `POST /login` | Credential stuffing (automated password guessing across many accounts) | per-IP | No user identity exists yet; IP is the only signal available pre-auth | Botnet with rotating residential IPs; must pair with per-account lockout on top |
| `POST /api/v1/orders` (B2B API) | One integration's buggy retry loop hammering the endpoint | per-API-key | Keys map to a specific issued credential the client controls; per-user would be too fine (many users share one backend integration) | Leaked key shared beyond its issuer; must pair with key-rotation and anomaly detection |
| Any endpoint in a multi-tenant SaaS | One customer's traffic spike starving every other customer | per-tenant (in addition to per-user/per-key) | Tenant is the actual "fairness unit" the business cares about; per-user alone lets one customer's 500 users collectively starve everyone else | Tenant resolution bugs mis-attributing requests; large legitimate tenants need higher ceilings, not just a shared bucket |

Fill in a row (or three) for your own system. If you can't name the threat in column two, you don't yet know why the key in column three is correct — go back to step 1.

## Pitfalls

- **Trusting client-supplied identity headers.** If `X-Forwarded-For`, a tenant ID, or any other key input can be set by the caller and isn't verified against something signed (a session, a validated API key), the key is trivially spoofable and the limiter enforces nothing.
- **Keying pre-auth traffic per-user.** There is no user yet on the login or signup path — this is the single most common gap that lets credential stuffing and account-creation abuse through untouched.
- **One key for endpoints with wildly different cost profiles.** A cheap read and an expensive report-generation call shouldn't necessarily share a bucket just because they share a key — the key answers "who," not "how expensive," and conflating them lets a user exhaust a shared budget on cheap calls and then get blocked from something unrelated (or vice versa).
- **Forgetting that a key can be too coarse *or* too fine.** Per-tenant is too coarse if you actually need to stop one abusive employee within an otherwise-fine tenant; per-user is too fine if the real threat is coordinated abuse spread across many accounts controlled by one actor. Match granularity to the threat, not to whatever identity happens to be handy.
- **Assuming IPv6 behaves like IPv4 for keying purposes.** A raw per-address key on IPv6 is nearly useless against an attacker with an allocated block; you generally need to key on a subnet prefix, and picking that prefix size is a judgment call, not a default.
- **Not revisiting the key when the threat model changes.** A key chosen for "stop scrapers" doesn't automatically also stop "stop one enterprise tenant's runaway automation" — new threats often need a new or additional key, not a tighter number on the old one.

## Terms used

- **Key** — the function (and its output) that maps an incoming request to the identity a rate-limit counter is tracked against.
- **NAT (Network Address Translation)** — a mechanism that lets many devices share one public IP address, which is why per-IP keys can lump unrelated users together.
- **CGNAT (Carrier-Grade NAT)** — NAT operated by an ISP across many customers at once, producing especially large shared-IP populations.
- **`X-Forwarded-For`** — an HTTP header used by proxies to record the original client IP; attacker-controlled unless stripped and re-set by a trusted edge.
- **Tenant** — in a multi-tenant system, the customer organization a request logically belongs to, as distinct from the individual user or API key making it.
- **Credential stuffing** — automated attempts to log in using large lists of previously leaked username/password pairs, typically distributed across many IPs to evade per-IP limits.
- **Key rotation** — replacing an issued API key with a new one, which resets whatever counters were tracked against the old key unless handled deliberately.

## Going deeper

- Read your own edge/CDN and API gateway provider's documentation on what identity signals they expose to a rate limiter by default (raw IP, verified client IP, TLS fingerprint, custom headers) — the available signal set differs by provider and by whether you're behind a proxy.
- Look at how your authentication layer resolves tenant ID from a request today, and confirm it's derived from a verified source (a validated JWT claim, a server-side session lookup) rather than a client-supplied field.
- If your system has any multi-tenant surface, find one endpoint today that's keyed per-user but not per-tenant, and ask whether a single tenant's aggregate traffic (summed across its users) could currently starve a different tenant.

## Check yourself

1. Why can't a login endpoint be protected with a per-user rate limit as its primary defense?
2. A B2B customer complains that their whole 300-person team gets rate limited together even though only a handful of employees are heavy users. What key is most likely being used, and what would fix it?
3. What makes an API key a *stronger* identity than an IP address, and what specific failure mode weakens that strength?
4. Why would a system deliberately apply *two* different keys to the same request instead of picking the single "best" one?
5. Name one situation where per-tenant keying could unfairly throttle a legitimate customer, and explain why it's a key problem rather than an algorithm problem.

<details>
<summary>Answers</summary>

1. There is no authenticated user identity available yet at the point a login request arrives — "per-user" requires a user to already be known, which is exactly what login is trying to establish. Pre-auth traffic has to be keyed on something available before authentication, typically per-IP (often paired with per-account lockout after the fact).
2. Most likely per-user (or per-session) keying, where each of the 300 employees gets an individual small budget instead of a shared team-level ceiling — but this is backwards from the complaint. The complaint describes the opposite failure: if they're being throttled "together," the system is probably keying per-tenant with too low a ceiling for a large customer. The fix is either a per-tenant limit sized to the customer's seat count/plan tier, or dropping to per-user keying so individual heavy users are isolated instead of the whole tenant absorbing one person's load.
3. An API key is stronger than an IP because it's an explicitly issued credential with an owner, not an incidental network artifact shared by whoever happens to be behind the same router — it's much harder to obtain a new one cheaply. That strength weakens the moment the key leaks (checked into a public repo, embedded in a distributable client) — at that point anyone with the leaked string inherits the "one identity" the limiter trusted.
4. Because a single request can carry multiple independent identities that fail differently — a request might have a spoofable IP but a verified API key and a verified tenant. Applying only one key means picking one failure mode to accept; layering keys means each control catches what the others miss (pre-auth network abuse, single-account abuse, single-tenant abuse) without any one of them having to do all the work.
5. A large, legitimate enterprise tenant with thousands of real users can generate traffic volume that looks, in absolute numbers, like the traffic a malicious actor would generate against a smaller tenant — if every tenant shares the same flat per-tenant ceiling, the big legitimate customer gets throttled purely for being large. This is a key/ceiling-sizing problem, not an algorithm problem, because the token bucket or window logic underneath is working exactly as designed — it's counting correctly against the right identity, it's just been given a budget that doesn't match that identity's real scale.

</details>

## TL;DR

- The key is *who the limiter thinks "one requester" is* — get it wrong and the algorithm underneath doesn't matter.
- **Per-IP**: free, works pre-auth, but shared by NAT'd users and cheaply evaded by IP rotation.
- **Per-user**: strong once authenticated, but blind to everything pre-login and to multiple accounts controlled by one actor.
- **Per-API-key**: a business identity as much as a technical one, but a single key can front thousands of end-users and leaks are catastrophic.
- **Per-tenant**: the fairness unit in multi-tenant systems — protects customers from each other, but a flat ceiling punishes legitimately large customers.
- Real systems layer multiple keys on the same request rather than picking one "best" key.
- Always start from the specific threat, not the available identity — the threat tells you which key an attacker can't cheaply rotate past.
- A key that's too coarse hides individual abuse inside a group; a key that's too fine misses coordinated abuse spread across many identities.
- Document the key choice next to the limiter config — it's the artifact that keeps the next engineer from "simplifying" away a layer they don't understand.
