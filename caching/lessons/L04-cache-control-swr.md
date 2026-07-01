# Lesson 4 — Cache-Control, TTL Design & Stale-While-Revalidate

> **Serve old content instantly, refresh silently, and evict the moment data changes — not the moment someone notices.**

**Tier:** Novice  ·  **Lesson handle:** A response annotated with a deliberately chosen Cache-Control policy and a stale-while-revalidate window, plus a table mapping three data classes to their TTL and to time-based vs event-based invalidation, with reasoning.

---

## Intuition

Picture a coffee shop with a menu board mounted above the counter. Laminated. Screwed into the wall. Customers walk in, glance up, and order immediately — there is no waiting, because the board was already there. In the kitchen, the manager is printing a revised menu on the laser printer. When it comes out, a staff member unclips the old one and clips up the new one. For roughly ninety seconds during that print job, every customer in the shop is ordering from a board that is technically out of date. Some prices might have changed a cent. The new seasonal drink isn't listed. And nobody — not the baristas, not the customers — cares, because the gap between "what the board says" and "what is actually true" is ninety seconds and a few pennies.

That is **stale-while-revalidate**. The board is the cached response. The printer running in the back is the background refresh. The customer standing at the counter is the HTTP request that would have waited thirty seconds if you had insisted on printing a fresh menu before anyone could see it.

Now imagine a different scenario. The espresso supplier calls in the middle of the afternoon: "We're out of oat milk — pulled from the menu immediately." The manager doesn't wait for the print cycle. She walks out, takes down the board, and writes "NO OAT MILK" in marker before hanging it back up. She doesn't trust the time-based cycle. The data changed and she knows it, so she invalidates immediately. That is **event-based invalidation**: something happened in the world that makes the cached fact wrong, so you evict it right now.

These two postures — "let the clock run out" and "evict the moment the data changes" — aren't competing philosophies. They're tools for different data. Most of this lesson is about learning which one to reach for, and how to express both choices through the `Cache-Control` header.

---

## What's Actually Happening

### Cache-Control: the header that carries the instructions

Every HTTP response can carry a `Cache-Control` header. It is a comma-separated list of directives that tell every cache in the chain — the browser, any CDN, any reverse proxy — exactly how to store and serve the response. The directives are not hints. They are instructions that any conforming cache implementation is expected to follow.

The critical thing to understand is that there is not one cache in the chain — there are several. A browser cache lives on the user's machine and stores responses per-origin, per-user. A shared cache (a CDN edge node, a caching reverse proxy like Vanguard or nginx with caching enabled) sits between many users and the origin. These two classes of caches obey different subsets of `Cache-Control` directives. That distinction is load-bearing. If you miss it, you will either leak personalized data into a shared cache or waste bandwidth by preventing CDN caching when you didn't mean to.

### The directives, one by one

**`max-age=N`** instructs any cache — browser or shared — to consider the response fresh for N seconds from the moment it was received. After N seconds the cached copy is stale. A stale copy may still be served (depending on other directives), but the cache knows it needs to revalidate before the next use, unless something else overrides that judgment. `max-age` is the workhorse directive. Most of your decisions will start here.

**`s-maxage=N`** does the same thing as `max-age`, but it applies only to shared caches. Browser caches ignore it. This lets you set a very short browser TTL (so users aren't stuck on old data on their own machines) while simultaneously setting a longer shared-cache TTL (so the CDN can absorb the load). If both `max-age` and `s-maxage` are present, shared caches use `s-maxage`; browsers use `max-age`. They do not average them or pick the larger. The more specific directive wins for each audience.

**`no-cache`** is one of the most misread directives in HTTP. It does not mean "do not cache." It means "you may store this, but you must revalidate with the origin before serving it to anyone." A cache obeying `no-cache` will store the response, but the next time a request arrives it will fire a conditional request to the origin — typically an `If-None-Match` with the stored `ETag` or an `If-Modified-Since` — and only serve the stored copy if the origin replies 304 Not Modified. The gain is that when nothing has changed, the full response body does not travel across the wire. The cost is that every request still incurs a round-trip to the origin. Use `no-cache` when data changes unpredictably and you cannot afford to serve stale copies, but you still want the bandwidth savings of conditional requests.

**`no-store`** is the real "do not cache." It instructs every cache to not store anything about the response — not the headers, not the body. Nothing. A cache obeying `no-store` is not allowed to use a stored copy even if it has one from a previous exchange. This is appropriate for responses that are genuinely sensitive: OAuth tokens, banking confirmations, anything where even a brief re-serve from a local store would be a security risk. The cost is that every request is a full origin round-trip with no reuse of any prior response.

**`private`** tells shared caches to not store this response at all. The browser may cache it, but CDNs and reverse proxies must not. Use this for responses that are user-specific: a dashboard showing your own account balance, a settings page keyed to your session. Without `private`, a CDN that caches the first user's personalized dashboard could serve it to every subsequent user — a cross-user leak that can be both a privacy violation and a correctness bug.

**`public`** is the inverse. It explicitly grants shared caches permission to store and serve the response, even in cases where they might otherwise be cautious — for example, when the request included an `Authorization` header, which makes some caches conservative by default. Most publicly cacheable resources don't need to state `public` explicitly, because any response lacking `private` and lacking authentication-sensitivity is already implicitly shareable. But stating it explicitly is good practice when you want to be unambiguous, particularly when working with CDN configurations that vary in their default assumptions.

### Browser cache vs shared cache: the mental model

Think of the browser cache as a personal notebook. It belongs to one user, lives on their device, and can safely store responses that are specific to them. Think of a CDN edge node as a whiteboard in a shared conference room. Anything written there is readable by whoever walks in next. This is the sharpest intuition test for `private` vs `public`: "If the next random person to walk in saw this response, would that be fine?" If yes, it can be public. If no, it must be private.

The directives that only apply to shared caches — `s-maxage` being the main one — exist precisely because the two caches have different purposes and different risk profiles. A personal notebook can afford to hold something slightly stale, because only you are reading it. The shared whiteboard needs tighter control, because it serves many people and a mistake is multiplied across all of them.

### Stale-while-revalidate: decoupling the user's wait from the data refresh

Once you understand `max-age`, the natural next question is: what happens when the clock runs out? Classically, the answer was: the cache must revalidate before it serves the response again. That means the user who arrives at T+max-age+1 waits for a round-trip to the origin before they see anything. If the origin is across the Atlantic, that wait is real.

`stale-while-revalidate=N` is an extension that breaks this synchrony. It says: "After the response goes stale, you may continue to serve the stale copy for up to N additional seconds, but you must kick off a background revalidation immediately." The user gets an answer now — not after a round-trip. The revalidation runs concurrently, in the background, and the next user gets a fresh copy. The user who landed at exactly the wrong moment (just as the TTL expired) absorbs the cost of triggering the refresh, but they do not wait for it.

A typical pairing looks like this:

```
Cache-Control: max-age=60, stale-while-revalidate=30
```

What this says: for the first 60 seconds, serve from cache with no questions asked. Between 60 and 90 seconds, serve the stale copy immediately but refresh in the background. After 90 seconds, the cache must revalidate before serving.

The window you choose for `stale-while-revalidate` reflects your tolerance for staleness. For a news homepage, 30 extra seconds of stale content while the CDN refreshes in the background is almost certainly fine — the alternative (every user waits for a round-trip when the TTL expires) is worse. For a stock quote widget, 30 extra seconds might be unacceptable. For a health-check status page, it might be fine. There is no universal answer; the right window depends on what the data represents and how much the user would care if it lagged.

### Time-based invalidation vs event-based invalidation

This is the most important conceptual fork in caching strategy, and most teams default to time-based invalidation without consciously choosing it.

**Time-based invalidation** means you set a TTL and trust the clock. The cached copy is served until the timer runs out, then discarded (or revalidated). You are explicitly accepting that, at worst, the data will be stale for up to TTL seconds. The appeal is simplicity — you set it once and forget it. The cost is that you might serve stale data for the full TTL window even when the underlying data changed one second after caching.

**Event-based invalidation** means you evict the cached entry the moment the underlying data changes. A write happens in the database — simultaneously, a purge request fires to the CDN, an eviction fires in Redis, and the next request fetches fresh. Done correctly, the window of staleness is measured in milliseconds, not minutes. The cost is complexity: you must wire up every write path to trigger the eviction. If you forget one write path, you have a silent staleness bug.

The choice is not about which is "better." It is about matching the mechanism to the data class:

- **Slowly-changing or immutable data**: time-based is fine. A static about-page that changes when the marketing team remembers to update it? Give it a `max-age` of an hour. If it's stale for 59 minutes, nobody will notice or care.
- **User-driven content that changes on explicit action**: event-based. A user publishes a blog post. They expect to see it immediately. A 5-minute TTL is not acceptable — they will refresh, see stale content, and file a bug. Evict on write.
- **High-frequency volatile state**: often not worth caching via HTTP headers at all, or cache for only a few seconds. Real-time data (current bid price, live score) either needs a near-zero TTL or a WebSocket, not a CDN.

The anti-pattern that kills teams: picking one global TTL for all responses (often 5 minutes or 1 hour) because it was the first value someone typed and it went into a shared constant. Static assets get stale. Dynamic user data gets cached too aggressively. Neither is right.

### Content-hashed filenames: the permanent cache for immutable assets

JavaScript bundles, CSS files, and images don't need to expire. Once `/app.a3f8c2.js` exists, it will never change — because if the content changes, the filename changes. The hash is derived from the content. A different file is a different URL.

This lets you serve these assets with:

```
Cache-Control: public, max-age=31536000, immutable
```

`max-age=31536000` is one year — effectively forever. `immutable` is a hint (not universally honored) that tells the browser not to bother with conditional revalidation even when the user presses refresh, because this URL will never serve different content.

The "invalidation" for these assets is not eviction — it is URL rotation. When the build produces `app.b9d1e4.js` (different hash, different content), the HTML references the new URL, and the old cached file becomes unreferenced garbage that silently expires.

This is the cleanest form of cache invalidation: the cache never needs to be told the old thing is wrong, because no one asks for it anymore.

---

## The Workflow (copy this)

Use this four-step workflow every time you make a caching decision for a new endpoint or asset type.

**Step 1 — Classify the data.**
Ask: How often does this data change? Who does it belong to? If it's wrong, how bad is that? Sketch an answer to each question before touching any code. The categories to aim for are roughly: immutable assets (content-hashed filenames), slowly-changing shared content (marketing pages, product catalog), user-specific data (dashboards, account pages), and volatile or real-time data (live scores, inventory counts).

**Step 2 — Choose the Cache-Control directives.**
Based on your classification:
- Immutable asset → `public, max-age=31536000, immutable`
- Slowly-changing shared content → `public, max-age=<short>, s-maxage=<longer>, stale-while-revalidate=<window>`
- User-specific → `private, max-age=<short>`
- Real-time or sensitive → `no-store` or `no-cache`

If there is a CDN in the chain, always ask: "Have I set `s-maxage` separately from `max-age`?" Forgetting `s-maxage` means the CDN uses `max-age`, which is often much shorter than you want for CDN caching.

**Step 3 — Decide: time-based or event-based invalidation?**
If staleness up to TTL is tolerable, time-based is sufficient — set the TTL and move on. If the user expects to see their own writes immediately (or within seconds), wire up event-based invalidation: the write path must send a purge/evict call to the CDN or cache layer. Write this down explicitly — "this endpoint uses event-based invalidation; purge is triggered by X write operation" — because undocumented invalidation logic is the first thing that gets broken by a refactor.

**Step 4 — Write the table.**
Before you finalize, fill out a small table (see artifact below) for each data class you're caching. The act of writing it down forces you to articulate the reasoning, which surfaces gaps — like realizing you haven't thought about what happens when a user edits their profile and the CDN still has their old avatar cached.

---

## Produce the Artifact

### Annotated response headers

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: public, max-age=30, s-maxage=300, stale-while-revalidate=60
ETag: "d8e8fca2dc0f896fd7cb4cb0031ba249"
Vary: Accept-Encoding
```

**Annotation:**
- `public` — safe for the CDN to cache; this is a product listing page, not user-specific data.
- `max-age=30` — browsers hold a fresh copy for 30 seconds before considering revalidation. Short enough that a user who refreshes after a price update will see the new price within half a minute.
- `s-maxage=300` — the CDN holds a fresh copy for 5 minutes. This absorbs the bulk of read traffic at the edge. The CDN TTL is longer than the browser TTL because the CDN has a purge API that event-based invalidation will call when a price changes; the browser does not.
- `stale-while-revalidate=60` — after 5 minutes (CDN fresh window), the CDN may serve the stale copy for up to 60 more seconds while revalidating in the background. The user who arrives at the 5-minute mark does not wait.
- `ETag` — enables conditional requests during revalidation; if content hasn't changed, origin returns 304 and the CDN refreshes its TTL without transferring the body.

---

### TTL and invalidation table (three data classes)

| Data class | Example | `max-age` (browser) | `s-maxage` (CDN) | `stale-while-revalidate` | Invalidation strategy | Reasoning |
|---|---|---|---|---|---|---|
| **Immutable asset** | `/app.a3f8c2.js` | 1 year (`31536000`) | 1 year | Not needed | URL rotation (new hash = new URL) | Content never changes at this URL; cache forever. No eviction needed because no one will ask for the old URL once the HTML references the new one. |
| **Shared, slowly-changing content** | Product listing page | 30 s | 300 s (5 min) | 60 s | Event-based (purge on price/inventory write) + time-based fallback | Shared across all users so CDN TTL can be longer. Event-based invalidation covers explicit writes; time-based covers anything missed. Short browser TTL keeps individual users from getting too stale. |
| **User-specific data** | Account settings page | 60 s | — (must not CDN-cache) | 10 s | Event-based (evict session's cached copy on settings write) | `private` keeps it out of CDN. Browser cache avoids redundant API calls during a session. Short SWR window gives quick staleness recovery after a save without blocking the page load. |

---

## Pitfalls

**Pitfall 1: Caching a personalized response as `public`.**
The tell: a user logs in and sees another user's account name, avatar, or data — or a team notices in CDN analytics that they're serving personalized HTML from cache with a very high hit rate. This happens when a response is `public` but the actual content is user-specific, often because the header was set on a base route that was later made conditional on authentication without updating the caching policy.
Fix: Audit every response that contains user-identifying information. Any response whose body differs per user must be `private`. If you are unsure, default to `private` and relax to `public` deliberately after confirming the response is identical for all users.

**Pitfall 2: Using `no-cache` when you meant `no-store` (or vice versa).**
The tell: sensitive data (tokens, medical records) is being stored by intermediate caches even though you intended it not to be — because you set `no-cache`, which still stores. Alternatively, performance is terrible because you set `no-store` on a resource that could have benefited from conditional requests.
Fix: Remember the rule: `no-cache` = "store but always check before serving." `no-store` = "do not store anything, ever." For sensitive data where the response itself must not be retained, use `no-store`. For data that changes unpredictably but where you want the bandwidth saving of 304 responses, use `no-cache`.

**Pitfall 3: One global TTL for all responses.**
The tell: someone finds a `CACHE_TTL = 300` constant in the codebase that is applied to every cached response regardless of type. Static assets get a 5-minute TTL instead of a year (causing unnecessary revalidation traffic). Volatile user data gets a 5-minute TTL instead of near-zero (causing stale data bugs that are hard to reproduce because they're time-dependent).
Fix: Classify your data classes as a first step, and set TTLs per class. At minimum, distinguish: immutable assets, shared content, user-specific content, and real-time/volatile data. Each class should have its own TTL and its own invalidation strategy.

**Pitfall 4: Forgetting `s-maxage` for the CDN.**
The tell: your CDN is caching everything for 30 seconds even though your traffic patterns would benefit from 5-minute edge caching, because `max-age=30` was set for browser freshness and no `s-maxage` was specified. The CDN falls back to `max-age`.
Fix: Whenever a CDN is in the architecture, set `s-maxage` explicitly alongside `max-age`. Decide what the right TTL is for the CDN (usually longer than the browser TTL, because you have a purge API) and state it. Do not let the CDN silently inherit the browser TTL.

**Pitfall 5: Declaring event-based invalidation but never wiring it up.**
The tell: a caching strategy document says "purge on write" but the write path in the application has no purge call. Every write goes to the database and stops. The CDN continues serving the cached version until the TTL expires. The data class was supposed to be event-invalidated, but in practice it's time-invalidated with a very long TTL and no safety net.
Fix: Treat the purge call as a required part of the write operation, not an optional optimization. Add a test or an alert that fires if a write operation returns successfully but no purge call was made. At minimum, document the purge dependency next to the write code so the next engineer knows it must not be removed.

**Pitfall 6: Setting `stale-while-revalidate` so long it becomes invisible staleness.**
The tell: users are consistently seeing data that is several minutes old, and the team can't figure out why — the TTL looks short, but the `stale-while-revalidate` window is an hour, so the cache is always serving stale content from that window rather than revalidating. The effective freshness of the response, from the user's perspective, is `max-age + stale-while-revalidate`, not just `max-age`.
Fix: Think of `stale-while-revalidate` as a grace window for background refresh, not as a way to silently extend the TTL. The window should be measured in seconds to tens of seconds for content that users expect to be reasonably fresh — long enough to absorb a background refresh round-trip, not so long it masks an invalidation problem.

---

## Terms Used

- **Cache-Control** — An HTTP response header containing a comma-separated list of directives that instruct browser and shared caches how to store, serve, and expire the response.

- **max-age** — A `Cache-Control` directive specifying, in seconds, how long any cache (browser or shared) should treat the response as fresh. After this window, the response is considered stale.

- **s-maxage** — A `Cache-Control` directive that overrides `max-age` specifically for shared caches (CDNs, reverse proxies). Browser caches ignore it. Used when you want a longer CDN TTL than browser TTL.

- **no-cache** — A `Cache-Control` directive meaning "you may store this response, but you must revalidate with the origin before serving it." Does not prevent storage; prevents serving without checking.

- **no-store** — A `Cache-Control` directive meaning "do not store anything about this response." The strongest privacy/security directive; every request must go to the origin with no reuse.

- **private** — A `Cache-Control` directive telling shared caches (CDNs, proxies) they must not store this response. The browser may cache it. Used for user-specific content.

- **public** — A `Cache-Control` directive explicitly granting shared caches permission to store the response. Useful when the request carries an `Authorization` header that might otherwise make shared caches conservative.

- **Browser cache** — A per-user, per-origin cache maintained by the web browser on the user's device. Obeys `Cache-Control` directives including `max-age` and `private`, but not `s-maxage`.

- **Shared cache** — A cache shared across multiple users, typically a CDN edge node or a caching reverse proxy. Obeys `s-maxage` in preference to `max-age`. Must not store responses marked `private`.

- **CDN (Content Delivery Network)** — A geographically distributed network of servers that cache and serve content close to users, reducing latency and origin load. Acts as a shared cache.

- **Stale-while-revalidate** — A `Cache-Control` extension directive (`stale-while-revalidate=N`) that permits a cache to serve a stale response immediately while simultaneously triggering a background revalidation. Decouples user-perceived latency from data freshness.

- **TTL (time-to-live)** — The duration for which a cached entry is considered fresh. Set via `max-age`, `s-maxage`, or backend cache-store expiry values.

- **Time-based invalidation** — A caching strategy in which entries expire automatically when their TTL elapses. Simple to implement; accepts staleness up to the TTL window.

- **Event-based invalidation** — A caching strategy in which a cached entry is evicted immediately when the underlying data changes, triggered by the write path. Minimizes staleness; requires wiring every write to a purge/evict call.

- **Content-hashed filename** — A filename that includes a hash derived from the file's content (e.g., `app.a3f8c2.js`). Because the URL changes whenever the content changes, these assets can be cached forever; invalidation is achieved by URL rotation rather than eviction.

- **Staleness** — The condition of a cached entry whose TTL has expired, meaning its content may no longer match the origin's current state.

- **Origin** — The authoritative source of truth for a resource — typically your application server or database — to which caches fall back on a miss or revalidation.

- **Invalidation** — The act of marking or removing a cached entry so that subsequent requests must fetch a fresh copy from the origin.

- **ETag** — An opaque identifier assigned by the origin to a specific version of a resource, used in conditional requests (`If-None-Match`) to enable 304 Not Modified responses during revalidation.

- **Vary** — An HTTP response header that tells caches which request headers must match for a cached response to be reused. `Vary: Accept-Encoding` means the cache stores separate copies for compressed and uncompressed requests.

---

## Going Deeper

**Read:** The HTTP/1.1 caching specification (RFC 9111) is the authoritative source for `Cache-Control` directive semantics. MDN's Cache-Control reference is a practical summary. Both are worth reading back-to-back with this lesson.

**Practice:** Take three real endpoints in a project you're working on — one static asset, one API response for shared data, one API response for user-specific data — and write out the `Cache-Control` header you would set for each, plus the invalidation strategy. Then check what the actual response headers say today. The gap between what you would choose and what exists is your first action item.

**Bridge to Rung 5 — the stampede problem:** You have now designed a TTL. You have chosen `max-age=300` for your product listing endpoint. Imagine that endpoint is hot — it is serving ten thousand requests per minute. At exactly T=300 seconds, the TTL expires for every one of those concurrent users at nearly the same moment. All ten thousand requests see a cache miss simultaneously and all of them race toward the origin. The origin, which was handling zero direct requests a moment ago, is suddenly handling ten thousand. This is the **cache stampede** (also called the thundering herd problem), and it is the subject of Rung 5. The fix — **request coalescing** — is what elevates caching from a performance trick to an availability feature. Understanding it requires everything you've learned here: what a TTL means, what a cache miss is, and how shared caches differ from browser caches. Rung 5 takes all of that and asks: what happens under load when the key goes cold?
