# Serving Private Bytes at the Edge
> A CDN only helps if it's allowed to cache the thing you're protecting — so caching and access control have to be designed together, not bolted on separately.

**Tier:** 9/10 - Serving Private Bytes at the Edge | **Lesson handle:** `serving-private-media-at-the-edge`

## Intuition

By this point in the ladder you have a working pipeline: files land in a bucket, get validated and scanned, and derivatives get generated (Lesson 8). Now someone actually wants to *look at* the photo, the video, the PDF. Millions of someones, maybe. And here's the tension that this lesson is about: the fastest way to serve bytes to the world is a CDN edge cache that never talks to your origin again after the first request — but the way you keep private media private is by checking, on every request, whether *this* user is allowed to see *this* file. Those two goals pull in opposite directions. A cache wants to say yes to everyone, forever. Access control wants to ask a question every time.

The naive instinct is to pick one. Either you skip the CDN for private media and take the origin-bandwidth bill and latency hit, or you skip access control and just make the URL "hard to guess" and hope nobody shares it. Both are wrong, and both are common in production systems that were built by someone who never sat down and thought about the two problems as one problem.

The resolution is a specific architecture: you push the *authorization decision* to the moment a signed URL or signed cookie is minted (which your app controls), and then you let the CDN cache the *response* to that already-authorized request, keyed so that a cached copy is only ever replayed to someone who was already found authorized in the past for that exact URL. The CDN doesn't re-check permissions on cache hits — it enforces a *token* that your app already checked. This lesson is about how that split works, why range requests and hotlinking complicate it, and where the seams are that leak private files if you get it wrong.

## What's actually happening

Recall the shape from Lesson 2: objects live in a bucket, private by default, addressed by key. Lesson 3 covered presigned URLs for the *write* path — the client uploads directly to storage. This lesson is the mirror image on the *read* path: how does a client fetch bytes directly from storage/CDN without your app server proxying every byte, while still respecting "only user X can see this file"?

There are two families of technique, and they compose:

**1. Signed URLs / signed cookies.** Your app, when a user requests to view a file, checks authorization (does this session own this file, or have access via a share) and then mints a token — either a signed URL for that one object, or a signed cookie that grants access to a whole path prefix. The token has an expiry and is bound to something (an IP, a path, a time window) that makes it hard to strip and replay elsewhere. The CDN edge validates the signature on the token — it can do this *without calling your origin*, because the signature was computed by your app with a shared secret and the CDN can verify it the same way (or the CDN's edge-compute layer holds the secret and validates it directly). Signed URLs are per-object; signed cookies are broader-scoped and better when a user is browsing a whole gallery or document set, because you don't have to sign every thumbnail individually.

**2. Immutable URLs.** This is the caching side of the same coin. Serving `avatar.jpg` at a URL that gets overwritten every time the user changes their avatar is a caching nightmare — CDNs and browsers will serve stale copies, or you'll disable caching entirely to be safe, which defeats the point of the CDN. The fix is the same technique you'd use for any static asset: bake a content hash or version into the key or query string (`avatar-a3f9c1.jpg`, or `?v=<sha256-prefix>`), so a given URL *always* means the same bytes forever. Old URLs simply become unreferenced; new content gets a new URL. Immutable URLs let you cache with effectively infinite TTL, because there's no invalidation problem — there's nothing to invalidate, only new URLs to start using.

Put together: your object keys are immutable (content-addressed or version-suffixed), and access to them is gated by short-lived signed tokens layered on top. The CDN caches the *response* aggressively (because the underlying bytes never change) but only serves it to requests carrying a valid, unexpired signature (because the token is what stands in for the authorization check).

Where this gets subtle is **caching a request whose validity is time-bound**. If the CDN caches the full response body keyed by URL, and the signed URL contains an expiry, you now have two different lifetimes fighting: the CDN's cache TTL and the signature's expiry. If the CDN cache outlives the signature, you get a strange but harmless situation — an expired-looking URL still serves cached content because the edge only checked the signature was *once* valid, not that it's valid *now*, if it's misconfigured to cache before validating on every hit. Correctly configured, the CDN validates the signature on every request (cheap, no origin round-trip) and only serves the cached body if that validation passes — so an expired token gets a fresh 403 even though the bytes are sitting right there in cache. This is the detail that separates "I set up signed URLs" from "I set up signed URLs correctly": validation has to happen on the cache-hit path, not just the cache-miss path.

**Range requests** are the next wrinkle. Video and large PDFs are not fetched as one blob — the client (a `<video>` tag scrubbing, a PDF viewer jumping to page 40) issues `Range: bytes=1048576-2097151` requests, and both your storage layer and the CDN need to honor `Accept-Ranges` and serve `206 Partial Content` correctly, including caching *ranges* rather than only whole-object responses. This matters for private media specifically because your signed-URL/cookie validation must apply uniformly regardless of range — you cannot accidentally let range requests bypass the auth check that whole-object requests get, and you cannot let the CDN serve a cached range from a *different* now-invalid token as if it were fresh.

**Hotlink defense** rounds this out. Even with signing, you generally also want to prevent your signed URLs (during their valid window) from being freely embeddable on third-party sites — someone could grab a currently-valid signed URL for a video and embed it on their own high-traffic page, and your CDN would happily serve it (the signature is valid!) while the bandwidth bill lands on you and the content leaks context-free. Referer/Origin header checks at the edge, plus keeping signature lifetimes short and scoped tightly (one object, one session, short TTL), are the standard mitigations. Note this is bandwidth/abuse defense, not access control — a valid signature is still a valid signature; hotlink checks are a second, independent layer.

```mermaid
sequenceDiagram
    participant U as User's browser
    participant App as App server
    participant CDN as CDN edge
    participant Store as Object storage (origin)

    U->>App: GET /photos/42 (session cookie)
    App->>App: check: does session own photo 42?
    App-->>U: 200 + signed URL (or Set-Cookie signed cookie)
    U->>CDN: GET https://cdn/.../photo-42-a3f9c1.jpg?sig=...&exp=...
    CDN->>CDN: verify signature + expiry (no origin call)
    alt cache hit, signature valid
        CDN-->>U: 200 (from edge cache)
    else cache miss, signature valid
        CDN->>Store: GET object
        Store-->>CDN: bytes
        CDN-->>U: 200 (cache now warm)
    else signature invalid or expired
        CDN-->>U: 403 (even if bytes are cached)
    end
```
**The app makes the authorization decision once; the CDN re-validates a cheap signature on every hit instead of re-asking the app.**

> **Common misconception:** "The CDN caching a private file is itself a security hole." It isn't, if the cached response is only ever served behind a valid signature check. The hole is when someone caches the response and *stops* validating on cache hits, or caches something keyed loosely enough (e.g., by object path alone, ignoring the signature) that any request for that path — signed or not — gets the cached bytes. Cache *key design* is where this bug actually lives.

Authorization itself still happens in your app, same as always: does this session own this object, is it shared with them, is their subscription active. Nothing about a CDN changes *who* is allowed to see a file — it changes *how expensively* that permission gets re-checked on every byte transferred. The pattern is: expensive check (DB query, session lookup) happens once, at token-mint time; cheap check (signature verification) happens on every subsequent request, at the edge, without touching your database or your app servers at all.

## The workflow (copy this)

1. **Object keys are immutable.** Never reuse a key for different content. On replace (new avatar, edited document), write a *new* key (content-hash suffix or version number) and update the reference that points to it. Old keys become orphans for lifecycle cleanup (Lesson 10), not overwrite targets.
2. **Client requests to view a file, hits your app, not storage directly.** e.g. `GET /api/photos/42`.
3. **App authorizes:** does the current session/user have permission to view object `photos/42`? This is a normal authorization check against your data model — ownership, share grants, org membership, subscription status.
4. **App mints a token bound to that decision:**
   - **Signed URL** for a single object: storage/CDN-native signing (e.g., a signed query string with expiry + signature), scoped to one key, short TTL (minutes to a couple hours depending on use case).
   - **Signed cookie** for a whole prefix: appropriate when the user is browsing many objects under one authorized scope (e.g., all files in a project they're a member of) — avoids signing every thumbnail URL individually.
5. **App returns the signed reference** (URL or sets the cookie) to the client — not the bytes.
6. **Client fetches directly from the CDN edge** using that signed reference.
7. **CDN validates the signature and expiry on every request, cache hit or miss**, before serving anything — this is the step that's easy to get wrong by caching before validating.
8. **CDN honors `Accept-Ranges` / `206 Partial Content`** for large media, caching per-range where supported, still gated by the same signature check.
9. **CDN applies hotlink checks** (Referer/Origin, tight TTLs) as a secondary bandwidth/abuse layer — independent of and in addition to signature validation.
10. **On revoke** (user removes access, deletes the file, unshares it): you cannot "unsign" an already-issued token before its expiry — this is why TTLs are kept short for sensitive content, and why deletion (Lesson 10) also purges from CDN cache so a still-valid-looking signature has no bytes left to serve.

## Produce the artifact

Design the signed-URL/cookie decision for **one concrete scenario** in your own system (or a plausible one: a private video-sharing app). Write down, in a short doc or comment block:

1. **Object key scheme** — show one example key and confirm it's immutable (what changes when the content changes: the key, or a pointer to the key?).
2. **Signed URL vs signed cookie** — which one for this scenario, and why (single object viewed once, vs. a gallery of many objects under one grant)?
3. **TTL choice** — how long does the signature stay valid, and what's the cost of it being too long (leak/hotlink window) vs. too short (broken playback mid-video, annoyed users re-requesting)?
4. **Cache key** — what does the CDN key its cache entry on? (Must include enough of the URL/token to avoid serving one user's authorized-cached response to a different unauthorized requester with a different or missing signature.)
5. **Revocation story** — if access is revoked right now, what's the worst-case window before it's actually enforced, and is that acceptable for this content's sensitivity?

This is a design artifact, not code — the goal is forcing yourself to answer the TTL/cache-key/revocation questions concretely instead of waving at "we use signed URLs" as if that's a complete answer.

## Pitfalls

- **Caching the response before validating the signature.** The single most common way private-media CDN setups leak: a misconfigured cache rule serves the cached body first and checks auth after, or caches keyed only on the path so *any* signature (or none) matches a cache hit.
- **Mutable URLs with long cache TTLs.** Set a long TTL on a URL whose content can change and either (a) users see stale content forever, or (b) you're forced to keep TTLs short everywhere and lose the caching benefit. Immutable keys sidestep this entirely — solve it at the naming layer, not the cache-config layer.
- **Signed cookie scope too broad.** A cookie signed for "this org's whole file prefix" is convenient but means a stolen cookie exposes everything under that prefix, not one file. Match scope to blast radius you're willing to accept.
- **No revocation plan for long-TTL tokens.** If someone unshares a file, a previously-issued signed URL with two more hours of validity still works. For most content this is an acceptable tradeoff for a short TTL; for genuinely sensitive content (legal documents, health records) it may mean TTLs need to be minutes, not hours, or you need an edge-side revocation list, which most CDNs make slow/expensive to update per-request.
- **Ignoring range requests in the auth path.** Building signed-URL logic that works for `curl` fetching a whole file, then discovering video scrubbing or PDF pagination breaks because range requests weren't tested through the same signing/validation path.
- **Treating hotlink defense as access control.** Referer checks stop casual embedding, not a determined attacker who can spoof headers — they're bandwidth/abuse hygiene, not a substitute for signature expiry.
- **Signing URLs for objects that were never validated.** If Lesson 4/6's validation and scan pipeline hasn't promoted an object out of quarantine, don't let a signed-URL flow accidentally make quarantined bytes reachable — the "ready" state check belongs in the authorization step (step 3), not just at upload time.
- **Forgetting the CDN cache on delete.** Deleting the object from origin storage doesn't retroactively evict CDN edge caches; a deleted file can keep serving from cache to anyone still holding a valid-looking signed URL until TTL expiry or explicit cache purge (tie-in to Lesson 10's deletion cascade).

## Terms used

- **CDN (Content Delivery Network):** A geographically distributed network of edge servers that cache and serve content close to the requester, reducing latency and origin load.
- **Edge:** A CDN server physically/network-close to the end user, as opposed to your "origin" (your storage/app server).
- **Signed URL:** A URL containing a cryptographic signature (and usually an expiry) proving that a specific authority (your app) approved access to that specific resource, valid until it expires.
- **Signed cookie:** Like a signed URL but scoped as a cookie covering a path prefix, so one grant covers many requests/objects without re-signing each one.
- **Immutable URL:** A URL guaranteed to always resolve to the same bytes for its lifetime, usually via a content hash or version token embedded in the key — enables indefinite cache TTLs with no invalidation problem.
- **Cache key:** The set of request attributes (path, query params, headers) a cache uses to decide whether two requests are "the same" and can share a cached response. Getting this wrong is the primary source of private-cache-serves-wrong-user bugs.
- **TTL (Time To Live):** How long a cached entry or a signed token remains valid before it must be refreshed/re-validated.
- **Range request:** An HTTP request (`Range` header) asking for a byte subrange of a resource rather than the whole thing, answered with `206 Partial Content`; essential for video scrubbing and large-file viewers.
- **Hotlinking:** Third-party sites embedding/linking directly to your hosted media, consuming your bandwidth and serving your content out of its original context.
- **Cache invalidation/purge:** Explicitly telling a CDN to discard a cached entry before its TTL expires, typically needed on delete or emergency content takedown.
- **Origin:** The authoritative source (your object storage / app server) that a CDN falls back to on a cache miss.

## Going deeper

- Read your CDN provider's documentation on signed URLs vs. signed cookies for private content — the exact signing algorithm, header names, and cache-key configuration differ enough between providers (and change over time) that this lesson deliberately stays provider-agnostic; verify current specifics before implementing.
- Look up how your storage/CDN provider handles `Range` requests and partial-content caching specifically — some cache range slices independently, others cache the whole object and slice at serve time, which changes cost and latency tradeoffs.
- Read up on Web Application Firewall (WAF) or edge-compute options (running small validation logic at the edge itself) if your provider supports it — this is often where the signature-validation-on-every-hit logic actually lives in production systems.
- Revisit Lesson 2 (Bucket Model) for the private-by-default posture this lesson builds on, and Lesson 10 (Lifecycle) for what happens to CDN caches and signed references when objects are deleted.

## Check yourself

<details>
<summary>Q1. Why can't the CDN just re-run your app's full authorization check on every cache hit?</summary>

That would mean every request — including cache hits — round-trips to your app server and database, which defeats the purpose of caching at the edge (and reintroduces the origin-load problem this whole lesson exists to avoid). Instead, the expensive check happens once when the app mints the signed URL/cookie; the CDN only re-validates a cheap cryptographic signature on every hit.
</details>

<details>
<summary>Q2. What problem do immutable URLs solve that plain long cache TTLs don't?</summary>

A long TTL on a mutable URL (same URL, changing content) means stale content gets served for the TTL duration whenever the underlying file changes. An immutable URL (new content = new key) has no staleness problem at all — a given URL always means the same bytes, so the TTL can be effectively infinite with no invalidation needed.
</details>

<details>
<summary>Q3. Why is caching-before-validating the signature the most dangerous misconfiguration in this whole design?</summary>

If the cache serves a cached body before checking whether the current request's signature is valid, an expired or unauthorized request can still receive a previously-cached response — silently defeating the access control the whole signed-URL scheme was built to provide, while looking like everything is working correctly.
</details>

<details>
<summary>Q4. A signed cookie and a signed URL both grant access — what's the actual tradeoff between them?</summary>

A signed URL is scoped to one object and is simple to reason about but has to be minted per-object, which is heavy if a user is browsing many objects at once (e.g., a gallery). A signed cookie covers a whole path prefix in one grant, which is efficient for browsing many objects, but widens blast radius — a stolen cookie exposes everything under that prefix, not just one file.
</details>

<details>
<summary>Q5. You revoke a user's access to a file, but they can still view it for two more hours. Is that a bug?</summary>

Not necessarily — it's the expected consequence of a signed URL/cookie's TTL not yet expiring; revocation isn't instantaneous unless you build an edge-side revocation check, which most CDNs make slow/expensive per-request. Whether the delay is acceptable depends on content sensitivity: fine for casual media, likely unacceptable for legal/health records, which argues for much shorter TTLs on sensitive content rather than assuming revocation is immediate.
</details>

## TL;DR

- Private media serving splits into two problems that must be designed together: **caching** (CDN wants to say yes forever) and **access control** (auth wants to check every time).
- Resolve it by having the app make the authorization decision **once**, at token-mint time; the CDN then only re-validates a **cheap signature** on every subsequent hit — no origin round-trip needed.
- **Signed URLs** scope to one object; **signed cookies** scope to a path prefix — pick based on whether the user is viewing one file or browsing many under one grant.
- **Immutable URLs** (content-hash or version in the key) eliminate the cache-staleness problem entirely, enabling long/infinite cache TTLs with no invalidation headaches.
- The most dangerous misconfiguration: caching a response **before** validating the signature, or keying the cache too loosely — either lets an unauthorized or expired request receive previously-cached private bytes.
- **Range requests** (video scrubbing, PDF paging) must go through the same signature validation as whole-object requests — don't let partial-content paths become an auth bypass.
- **Hotlink defense** (Referer/Origin checks, short TTLs) is bandwidth/abuse hygiene, not a substitute for signature expiry — a valid signature is still valid regardless of who's embedding it.
- **Revocation isn't instant** — a signed token remains valid until its TTL expires; match TTL length to how sensitive the content is and how bad a stale-access window would be.
- **Deletion must purge the CDN cache**, not just the origin object — otherwise a deleted file can keep serving from edge cache to anyone with a still-valid-looking signed reference.
