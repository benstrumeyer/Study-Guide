---
title: "Caching & Invalidation — Debugging at Staff Level"
tags: [caching, invalidation, debugging, incident-response, redis, cdn, study-guide]
---

# Caching & Invalidation: Debugging at Staff Level

> A cache bug rarely announces itself as a bug — it announces itself as "the data is wrong," "the site is slow," or "that user saw something they shouldn't have," and your first job is to recognize that a cache is even in the story. Debugging this layer is the discipline of proving where the second source of truth started disagreeing with the first.

Most bugs throw. Cache bugs *serve* — confidently, quickly, and wrongly. There is no stack trace for "this entry is thirty seconds stale," no exception for "this personalized page got cached in a shared layer." The failure is a correct-looking answer that happens to be from the wrong moment or the wrong tier. So debugging caches is less about reading crashes and more about *establishing which copy answered and whether it was allowed to*. This playbook is how a staff engineer does that under pressure.

---

## How this layer fails

The failures cluster into a small number of characteristic shapes. Learning to name the shape from the symptom is half the battle:

- **Staleness (the entry is old).** The origin changed; the cached copy didn't get the memo. The user sees yesterday's price, the old title, the deleted comment. This is the default cache failure and the one everyone expects — which is exactly why the *other* shapes fool people.
- **Read-your-writes violation (the entry is old for the one person who can't tolerate it).** A user saves, reloads, and sees the pre-save value because their read hit a cache entry or a replica that hadn't caught up. The system is "working as designed" and the user is certain the save failed. Technically staleness, but psychologically a different, more urgent bug.
- **Cross-user leak (the entry is *someone else's*).** A personalized response — one user's account page, cart, or token — got stored in a shared tier keyed only by URL, and the next user requesting that path is served the first user's data. This is not a performance bug; it's a security incident wearing a caching costume, and it is the single most dangerous thing this layer does.
- **Stampede / thundering herd (the cache stopped protecting the origin).** A hot key expired under concurrency, every in-flight request missed at once, and they all hammered the origin simultaneously — often cascading into an origin outage precisely at peak load. Presents as a latency spike and origin saturation, not as "wrong data."
- **Eviction storm (the working set stopped fitting).** Memory hit the ceiling, the eviction policy started throwing out entries as fast as they're created, and the hit ratio collapsed. You're now paying origin cost for values you computed one second ago and immediately discarded.
- **Invalidation gap (the delete didn't reach everywhere).** The write invalidated one tier but not another — the app cache cleared but the CDN edge didn't, or the edge cleared but a warm origin shield refilled it with the old copy. Staleness that survives a purge you *know* you issued.
- **Key-fragmentation (the hit ratio silently rotted).** Something got folded into the cache key that shouldn't be — a timestamp, a request ID, an un-normalized query param, an unexpected `Vary` — multiplying entries and shattering the hit ratio without any error anywhere.
- **Clock-driven weirdness (freshness math on a wrong clock).** A skewed clock makes TTLs expire early, live too long, or makes cross-region Last-Write-Wins silently drop the newer write. Freshness behaves impossibly because the substrate lied about `now`.

---

## The triage sequence

The first fifteen minutes have an order, and the order exists because each step either localizes the fault or rules out a whole class cheaply before you spend expensive attention:

1. **Classify the symptom into wrong-data vs slow vs leaked — first, before touching anything.** These three point at disjoint failure sets. Wrong-data → staleness / invalidation / read-your-writes. Slow → stampede / eviction / miss-cascade. Leaked → the security shape, which changes everything about how you proceed (see "When to stop"). Misclassifying here sends you debugging the wrong layer for an hour, so you spend thirty seconds getting it right.

2. **Establish whether a cache is even in the path, and which one.** Read the response headers off the wire and find which tier served it (the `Age` header, the vendor cache-status header, whether you're being handed a `Cache-Control: private` or not). Bypass the cache once — fetch straight from the origin — and see if the symptom vanishes. If bypassing the cache fixes it, you've confirmed the cache is the culprit and localized the *layer*. If it doesn't, the cache is innocent and you've saved yourself from debugging it.

3. **Check what changed recently.** Cache behavior is stable until something perturbs it: a deploy that altered a cache key or TTL, a config change to an eviction policy, a traffic surge, a Redis restart that emptied the keyspace. Overlay the symptom's start time against deploy markers. The vast majority of cache incidents begin at a deploy, and finding that correlation often *is* the diagnosis.

4. **Read the vital signs in the right order for the symptom class.** For slow: hit ratio and origin request rate overlaid (collapsed ratio = eviction or fragmentation; spiked origin with intact ratio = stampede). For wrong-data: whether the write path fires an invalidation at all. For leaked: the `private`/`public` marking and the cache key at the shared tier. You look at the gauge the symptom class points to, not every gauge.

The logic of the order: you classify (cheap, decisive) → confirm the cache is guilty and which one (cheap, eliminates innocent layers) → find the perturbation (usually the answer) → *then* read the detailed instruments (expensive attention, now aimed).

---

## Localizing the fault

The whole search-space is the chain — browser → CDN edge → origin shield → app cache / Redis → database replica → primary. Debugging efficiently means cutting that chain in half, not walking it end to end:

- **Bypass-bisection.** The fastest cut. Request the same resource with caching progressively disabled from the outside in: as a cache-busting URL (defeats the edge), then directly against the origin (defeats the CDN entirely), then with the app cache disabled for that request if you have a flag for it. The layer at which the symptom *disappears* is the layer holding the bad copy. One or two requests can eliminate half the chain.

- **Vantage-bisection.** Fetch the same URL from different observers — an authenticated vs anonymous user, two different regions, origin-direct vs through-the-CDN — and diff the responses and headers. Where the answers *diverge* is where the offending tier lives. A leak shows up here instantly: the same URL returning different users' data depending on who asks means a shared tier is keyed wrong.

- **Key-bisection for fragmentation.** When the hit ratio rotted, the question is "what's in the key that shouldn't be?" Enumerate the actual distinct keys being written for one logical resource (via keyspace scanning or by logging the computed key). If you expected one key and find thousands, something request-specific leaked into it — bisect by stripping key components until the cardinality collapses back to what you expected.

- **Time-bisection for staleness.** Read the `Age` header or the entry's remaining TTL. If `Age` is well under `max-age`, the entry is *fresh* and your bug is not staleness — it's an invalidation gap (the entry should have been deleted on a write and wasn't). If `Age` is near `max-age`, it's ordinary TTL staleness. That one number splits "the TTL is too long" from "the invalidation never fired," which are completely different fixes.

The meta-principle: every bisection here exploits the fact that the chain is *ordered and observable at each hop*. You never have to reason about the whole chain at once; you only have to find the one hop where the answer changes.

---

## The hard bugs

These are the ones that eat days. Each has a signature and a way a staff engineer corners it.

- **The cache-aside update race.** Two requests interleave: a reader loads the old value from the DB, then a writer updates the DB and refreshes the cache, then the slow reader finally writes *its* stale value into the cache — leaving it wrong indefinitely, long after every write has settled. The signature is staleness that *survives* correct writes and never self-heals until the TTL expires. You corner it by reproducing under `MONITOR` and reading the command sequence: the tell is a cache write with no corresponding fresh read behind it, ordered after the real update. The fix is the invalidate-on-write discipline (delete, don't update), which removes the racy write entirely — but you have to *see* the race to trust that fix.

- **The read-your-writes ghost.** Reproduces only for the user who just wrote, only for a few seconds, only sometimes — because it depends on which replica or cache entry their read happened to land on. Classic heisenbug: it vanishes when you slow down to inspect it, because the replica catches up in the pause. You corner it not by catching it live but by *reasoning about the topology*: a write to primary plus a read that can hit a lagging replica or an un-invalidated cache entry is sufficient to produce it, deterministically, in your head. Then you reproduce it on purpose by forcing the read to the replica immediately after the write. The fix is session pinning or synchronous invalidation.

- **The correlated-expiry stampede.** A thousand keys were populated together (a deploy warm-up, a bulk import) and all carry the same TTL, so they all expire on the *same tick* and stampede in unison — an outage that recurs on a clock-like interval and is invisible between occurrences. Single-key concurrency tests never catch it because the pathology is *across* keys. You corner it by looking at origin-load *periodicity*: a spike every N minutes, N matching a TTL, is the fingerprint. The fix is jittered TTLs so the herd disperses across time.

- **The invalidation-gap phantom.** You issue a purge, it reports success, and the content is *still* stale — because a warm origin shield refilled the edges from its own un-purged copy, or one tier's purge silently no-op'd. The signature is "I definitely invalidated this and it's still wrong," which makes engineers doubt their own eyes. You corner it with vantage-bisection across layers: fetch from the edge, then force-fetch from behind the shield, then origin-direct, and find the layer still holding the corpse. The durable fix is often to sidestep purge entirely with content-hashed/versioned URLs — new content, new name, nothing to invalidate.

- **The clock-skew coherence bug.** Two regions running Last-Write-Wins, one with a drifting clock, and the "older" timestamp is actually the newer write — so reconciliation silently drops real data, non-deterministically, in a way no application log will ever show as an error. This is the nightmare because the fault is *outside your code entirely*. You corner it by refusing to trust the timestamps: check NTP sync on the nodes first, and when you find skew, you've found a whole class of "impossible" divergences at once. The design-level fix is to stop relying on wall-clock ordering — use a CRDT or a strongly-consistent store for the values that can't tolerate a dropped write.

---

## False trails

Some symptoms in this domain reliably point the confident debugger at the wrong cause. Knowing them in advance saves the wasted hour:

- **"The database is slow, so it's a database problem."** Often the DB is slow *because* the cache stopped absorbing reads — a collapsed hit ratio or a stampede is driving origin load the DB was never provisioned for. The DB is the victim, not the culprit. Check the hit ratio before you tune a single query.

- **"Latency is fine on average, so caching is healthy."** Averages are where cache tail-latency goes to hide. A stampede or a miss-cascade lives entirely in p99; the mean stays flat while a slice of users suffers badly. Trust percentiles and traces, never the average.

- **"I lowered the TTL and it's still stale."** If the entry is stale *before* its TTL should expire, or stays stale after you shortened it, the problem was never the TTL — it's an invalidation gap or a clock issue. Endlessly shrinking the TTL is the reflexive wrong move; it masks the symptom slightly while never touching the cause, and eventually it just recreates a stampede.

- **"Clearing the cache fixed it, so the cache was the bug."** A flush fixes *any* stale-data symptom temporarily regardless of root cause — including bugs where the real fault is a write path that fails to invalidate. "It came back after a while" means you treated the symptom; the invalidation logic is still broken and will re-stale on the next write.

- **"It only happens in production, so it's an environment problem."** Cache bugs are disproportionately prod-only *by nature* — staging has one instance (no cross-instance staleness), low concurrency (no stampede), a warm small keyspace (no eviction), and one region (no coherence). The prod-only-ness isn't a red herring pointing away from caching; it's a *confirmation* that you're looking at a concurrency-, scale-, or topology-dependent cache failure that staging structurally cannot reproduce.

---

## When to stop debugging

Root-causing is a luxury that customer impact can revoke. The staff-level judgment is knowing the moment to stop understanding and start stabilizing — and doing it without destroying the evidence you'll need later.

**Mitigate-first the instant it's a leak.** A cross-user data leak is not a bug you get to calmly root-cause with users exposed. The moment triage classifies the symptom as "one user seeing another's data," you stop investigating and *stop the exposure* — pull the offending response out of the shared cache, flip the endpoint to `no-store` / bypass, or disable the shared tier for that path. Understanding *how* the personalized response got shared can wait; every second it's live is another disclosure. This is the one failure where mitigation unambiguously precedes diagnosis.

**Rollback-first when a deploy is the perturbation.** If triage step 3 pins the symptom's start to a specific release and users are actively harmed, roll back and investigate the reverted diff at leisure. You do not owe production a live root-cause. A cache-key or TTL change is trivially reverted and the pressure evaporates the moment traffic returns to the known-good behavior.

**Stabilize a stampede before you explain it.** An origin buckling under a herd needs the pressure relieved *now* — serve stale-while-you-fix, add the coalescing guard, or shed load — before you sit down to understand which key expired and why. A saturated origin can take everything down while you're still reading traces.

**Preserve evidence while you mitigate — this is the part amateurs skip.** Before you flush the cache (which destroys the stale entry that *is* your evidence), capture it: dump the offending key's value and TTL, save the response headers, screenshot the dashboard at the moment of failure, note the exact timestamps. A flush that fixes the symptom also erases the proof of what went wrong, and you'll be reconstructing it from nothing at the postmortem. The discipline is: **capture, then mitigate, then root-cause** — snapshot the crime scene, stop the bleeding, and only then investigate with the evidence safely in hand. A cleared cache is a cleared witness.

The through-line of stopping well: mitigation and diagnosis are separate jobs, and conflating them gets people hurt. You stabilize to end the impact, you preserve to enable the postmortem, and you root-cause on your own schedule once no user is paying for your curiosity.

---

## See also

- [Tools — the instruments this playbook reaches for](./tools.md)
- [Concepts ladder — the ten rungs whose failures these are](./concepts.md)
- [Dictionary — every term used here, defined](./dictionary.md)
- [L03: cache-aside & write strategies](./lessons/L03-cache-aside-strategies.md)
- [L05: cache stampede & coalescing](./lessons/L05-stampede-coalescing.md)
- [L07: read-your-writes consistency](./lessons/L07-read-your-writes.md)
- Sibling guides: [Incident response](../incident-response/_index.md) · [Distributed systems](../distributed-systems/_index.md) · [Debugging](../debugging/_index.md)
