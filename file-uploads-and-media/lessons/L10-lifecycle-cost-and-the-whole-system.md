# Lifecycle, Cost, and the Whole System
> Files don't just get created — they age, get abandoned, get deleted, and get billed for every byte that ever leaves your bucket, and the system that handles all of that gracefully is the one that doesn't wake you up at 3am.

**Tier:** 10/10 - Lifecycle, Cost, and the Whole System | **Lesson handle:** `lifecycle-cost-and-the-whole-system`

## Intuition

Every lesson before this one was about getting a file *in*: presigned URLs to skip your server, validation to not trust the client, events and jobs to process it, quarantine to not get owned, multipart for big files, derivatives for different contexts, and signed CDN URLs to serve it back out. That's the happy path, and it's maybe 60% of the actual work.

The other 40% is what happens *after* the upload succeeds, and it's the part most teams skip until it bites them. A user uploads a video, abandons the upload halfway, and now there's an orphaned multipart upload burning storage forever. A user deletes their post, but the images referenced by it live on in the bucket, un-billed-for in anyone's mental model until the invoice arrives. Two users upload byte-identical files and you store both, twice. Nobody notices any of this because storage doesn't crash — it just quietly gets bigger and the bill quietly gets bigger with it, dominated not by storage itself but by the bytes leaving through the CDN. And when something *does* go wrong — a stuck job, a missing derivative, a spike in egress — there's no dashboard telling you which stage of the pipeline broke.

This lesson is the "whole system" lesson: you've built all the pieces, now you have to run them as a system that ages gracefully, costs a predictable amount, and tells you when it's sick. Think of it as the difference between building a car and being responsible for a fleet — the fleet has maintenance schedules, fuel budgets, and a dashboard, not just an engine.

## What's actually happening

Four separate but related problems live under "lifecycle and cost," and it's worth naming them precisely because each has a different failure mode:

**1. Lifecycle rules — storage that manages its own aging.** Not everything you store should live forever at the same cost. A quarantine object that never got promoted after 24 hours is garbage. A video original that hasn't been accessed in a year might belong in cold/archive storage instead of hot storage. Object storage systems let you attach rules to a bucket or key prefix that say "after N days, do X" (transition storage class, or delete) — this runs automatically, off your infrastructure, so you don't need a cron job babysitting it.

**2. Orphan reaping — cleaning up what the happy path never got to.** Every "async" step in your pipeline (upload → event → job → derivative) has a way to get abandoned partway: an incomplete multipart upload where the client vanished before completing it, a job that got dropped from the queue, a quarantine object whose scan never ran because the worker crashed. None of these show up as errors — they show up as *silence*. You need something that periodically asks "what's been sitting half-finished for too long?" and cleans it up.

**3. Deletion cascade — deleting the thing users think they deleted.** When a user deletes a post with an attached photo, deleting the database row is not the same as deleting the file. If you don't explicitly cascade the delete to storage (the original *and* every derivative *and* anything referencing it), you get storage that grows monotonically forever, decoupled from what any user thinks exists. This is the single most common lifecycle bug: delete logic that was designed before derivatives and CDN caching existed, and never got extended.

**4. Cost model — understanding what you're actually paying for.** New engineers assume storage is the expensive part. In systems that serve files to users, egress (bytes leaving the storage provider's network, typically through a CDN) is usually the dominant cost, not storage-at-rest. A million users streaming a 50MB video costs vastly more in egress than storing that video costs in a year. This reframes almost every earlier decision: a CDN in front of storage isn't just a performance feature — it's a cost control, because CDN cache hits serve from edge (cheap) instead of hitting origin storage egress (expensive) on every request. Dedup (storing one copy of byte-identical content instead of N) helps storage cost; it does nothing for egress cost, which scales with *views*, not with *copies stored*.

Put together, these four problems compose into "the whole system": upload happy path (Lessons 3-8) → serving path (Lesson 9) → and now the aging, cleanup, and economics that keep the first two sustainable over months and years instead of just working in the demo.

```mermaid
flowchart TD
    A[Object uploaded to quarantine] -->|scan passes, promoted| B[Live object + derivatives]
    A -->|scan never completes / fails| C[Orphan reaper: delete after TTL]
    B -->|user deletes source record| D{Delete cascade fires?}
    D -->|yes| E[Original + derivatives + CDN purge]
    D -->|no, forgotten| F[Orphaned storage, billed forever]
    B -->|not accessed in N days| G[Lifecycle rule: transition to cold storage]
    B -->|incomplete multipart abandoned| H[Lifecycle rule: abort incomplete uploads after TTL]
```
**Everything that isn't explicitly cleaned up becomes a permanent, silent line item on your bill.**

> **Common misconception:** "Deleting the database record deletes the file." It doesn't — the database row and the storage object are two independent systems connected only by the code you wrote to keep them in sync. If that code has a bug, forgets a derivative, or just doesn't exist yet because derivatives were added after the delete endpoint was written, the file lives on in storage, fully billed, referenced by nothing.

## The workflow (copy this)

This is less a linear procedure and more a checklist of systems to have in place, roughly in order of how painful their absence is.

**1. Deletion cascade — make delete actually mean delete.**
Whenever a record that owns a file is deleted (a post, a user, an attachment), the deletion handler must:
- Delete the original object.
- Delete every derivative (thumbnails, transcodes, responsive variants) — this means your data model needs to know what derivatives exist for a given original (see Lesson 8's fan-out — track derivative keys, don't just glob-guess them later).
- Purge or invalidate any CDN cache entries for that key (otherwise a "deleted" file keeps being served from edge cache until it naturally expires).
- Handle the ordering: soft-delete the database record first (so the app stops referencing it), *then* delete storage asynchronously via a job — don't do synchronous storage deletes in the request path, for the same "don't block on someone else's infra" reason you never bufferred uploads through your app server.

**2. Lifecycle rules on the bucket — let the storage system age things for you.**
Configure rules (most object storage providers support this natively, no code required) for at least:
- Abort/delete incomplete multipart uploads after a TTL (e.g., 1-7 days) — this alone prevents a surprisingly common source of silent storage growth.
- Delete quarantine-prefix objects after a short TTL (24-48h) if they were never promoted — belt-and-suspenders alongside your own reaper, since a scan worker can die.
- Transition old, cold originals to a cheaper storage class after N days of no access, if your provider supports access-based rules and your data has a genuine "hot then cold" access pattern (user-uploaded photos viewed once at upload and rarely again are a good fit; frequently-re-served content is not).

**3. Orphan reaping job — the sweep for everything a rule doesn't catch.**
A scheduled job (hourly or daily, depending on volume) that asks: "what's inconsistent between my database and my storage?" Concretely:
- Objects in storage with no corresponding "ready" database record older than some grace period (failed or abandoned pipeline runs).
- Database records marked "ready" with no corresponding object in storage (a delete that ran against storage but not the DB, or a race condition) — these should alert, not silently self-heal, because they mean users are seeing broken media.
- Jobs in the pending-to-ready state machine (Lesson 5) stuck in "pending" past a timeout — retry once, then alert.

**4. Cost observability — know what you're spending before the invoice tells you.**
- Track egress separately from storage cost; if your provider's billing dashboard doesn't split them clearly, tag or bucket-separate traffic so you can.
- Monitor CDN cache hit ratio for your media paths specifically — a dropping hit ratio (e.g., from cache headers regressing, or a change in URL structure that broke immutability) silently multiplies your origin egress bill.
- Alert on storage growth rate, not just absolute storage size — a sudden change in the growth *slope* is usually the first visible symptom of a broken deletion cascade or a reaping job that stopped running.

**5. Dedup (optional, do this last, only if you've measured it matters).**
If users frequently upload byte-identical content (common in some apps, rare in others), hash the content (e.g., SHA-256) after upload and before promoting, and if a matching hash already exists, point the new record at the existing object instead of storing a second copy. This needs reference counting (don't delete an object until nothing points to it anymore) which adds real complexity — only take this on if storage cost, not egress cost, is actually your bottleneck, since dedup does nothing for egress.

```mermaid
sequenceDiagram
    participant U as User action
    participant App as App server
    participant DB as Database
    participant S as Object storage
    participant Reaper as Orphan reaper (scheduled)

    U->>App: Delete post with photo
    App->>DB: Soft-delete post record
    App->>S: Enqueue async delete job (original + derivatives)
    App->>S: Purge CDN cache for those keys
    Note over S: If this job silently fails, nothing else notices
    Reaper->>DB: Find "ready" records with no live storage object
    Reaper->>S: Find storage objects with no matching DB record
    Reaper->>App: Alert on mismatches past grace period
```
**The reaper exists specifically to catch the delete-job failures nothing else will notice.**

## Produce the artifact

Write a one-page **lifecycle and cost runbook** for a hypothetical (or real) file-upload feature you own or are designing. It should answer, concretely:

1. **Deletion map** — list every place a "delete" can be triggered (user deletes post, user deletes account, admin takedown, etc.) and for each, what storage objects must be deleted (original + which derivatives) and whether that's currently implemented, async, and CDN-purge-aware.
2. **Lifecycle rules** — what bucket-level rules exist or should exist (incomplete multipart TTL, quarantine TTL, cold storage transition), with actual TTL numbers you'd choose and why.
3. **Reaper job spec** — what it checks, how often it runs, what it does on a mismatch (delete vs alert), and who gets paged.
4. **Cost model, one paragraph** — in your system, is cost dominated by storage-at-rest or egress? What's the biggest lever you have to reduce it (CDN cache hit ratio, storage class transitions, dedup, egress reduction via smaller derivatives)? Be honest if you don't have the numbers — "I'd instrument X to find out" is a legitimate answer for this artifact; do not invent a percentage.
5. **One dashboard tile** you'd add tomorrow if you could add exactly one, and why it's the highest-leverage piece of observability you don't currently have.

This is deliberately not code — it's the operational thinking that a senior engineer applies once the feature is "done" and now has to survive in production for years.

## Pitfalls

- **Treating "upload works in the demo" as "the feature is done."** The demo never runs long enough to show orphaned multipart uploads, abandoned quarantine objects, or a growing storage bill. Those show up in month 3, not day 1.
- **A delete endpoint written before derivatives existed, never updated when derivatives were added.** This is the single most common way deletion cascades silently rot: someone adds thumbnail generation in Lesson 8's style months after the delete endpoint shipped, and nobody goes back to teach delete about the new derivative keys.
- **Assuming storage cost is the main cost.** Optimizing storage class or adding dedup while ignoring a low CDN cache hit ratio is optimizing the wrong line item — egress usually dwarfs storage-at-rest for anything serving files to real users.
- **Synchronous storage deletes in the request path.** Deleting a large original plus N derivatives plus purging CDN cache is multiple network calls to someone else's infrastructure — exactly the "don't block your server on other people's I/O" lesson from Lesson 1, now applying to the exit path instead of the entry path.
- **A reaper that silently auto-deletes ambiguous cases.** If the database says an object should exist and storage doesn't have it, that's a user-facing bug (broken image) — the reaper should alert a human, not quietly "clean up" by deleting the now-dangling database reference, because that hides the bug that caused it.
- **No alerting on storage growth rate.** Absolute storage size is a lagging, noisy signal. A sudden change in the growth slope is the earliest cheap signal that a delete cascade or reaping job broke.
- **Dedup without reference counting.** If two records point at one object and you delete based on "does any record reference this," a naive implementation that just checks the record being deleted will delete an object still in use by someone else. Dedup is only safe with real reference counts, and it's genuinely extra complexity — don't add it speculatively.
- **CDN cache not purged on delete.** Because Lesson 9 taught you to prefer immutable, long-lived cache headers for performance, deleting the origin object doesn't remove it from edge caches — a "deleted" file can keep serving from CDN edges until the cache entry naturally expires, unless you explicitly purge or invalidate.

## Terms used

- **Lifecycle rule** — a policy attached to a storage bucket or key prefix that automatically transitions or deletes objects after a condition (age, access pattern) is met, without custom code.
- **Orphan** — a piece of state (a storage object, a database record, an in-progress job) left behind by a pipeline stage that was abandoned or failed partway, with nothing pointing to it or nothing referencing it anymore.
- **Reaper / sweep job** — a scheduled background job that finds and cleans up (or alerts on) orphans and other inconsistencies between systems that are supposed to stay in sync.
- **Deletion cascade** — the full chain of deletes that must happen when a user-facing "delete" action fires: database record, storage original, every derivative, and CDN cache invalidation.
- **Egress** — data leaving a storage or CDN provider's network to a client; typically billed per byte and, for file-serving systems, typically the dominant cost driver.
- **Storage class / storage tier** — a pricing/performance tier for stored objects (e.g., frequently-accessed "hot" tier vs. cheaper, slower-to-retrieve "cold"/archive tier), chosen per-object or via lifecycle rule based on access pattern.
- **Cache hit ratio** — the fraction of requests a CDN serves from its edge cache versus forwarding to origin storage; directly controls how much egress cost you pay at the origin.
- **Dedup (deduplication)** — storing one copy of content that's byte-identical across multiple uploads/records instead of one copy per upload, usually via content hashing, and requiring reference counting to know when it's safe to delete.
- **Reference counting** — tracking how many live records point at a shared storage object, so it's only deleted once the count reaches zero.
- **Incomplete multipart upload** — a multipart upload (Lesson 7) that was started but never completed or aborted; most object storage providers bill for the parts already uploaded until it's cleaned up.
- **Observability (in this context)** — dashboards, metrics, and alerts specifically for the upload pipeline's health: queue depth, job failure rate, cache hit ratio, storage growth rate, and reaper findings.

## Going deeper

- Read your storage provider's documentation on lifecycle/bucket policies and object versioning interactions — versioning (keeping old versions of an overwritten object) has its own lifecycle implications and can silently multiply storage cost if lifecycle rules aren't also applied to old versions.
- Look into your CDN provider's cache invalidation/purge API and its latency characteristics (instant vs. eventually-consistent) — this determines how strict your deletion-to-actually-gone SLA can be.
- If your system is large enough to consider dedup, research content-addressable storage patterns (storing objects keyed by their content hash rather than an arbitrary key) — it makes dedup close to free structurally, at the cost of needing a separate mapping from "logical name" to "content hash key."
- Explore your cloud provider's cost allocation/tagging tools so storage and egress for your media pipeline show up as their own line items instead of being buried in an undifferentiated bill — you cannot manage what you can't see broken out.

## Check yourself

1. A user deletes their profile photo. The database record disappears immediately, but three months later you notice the original file and its five derivatives are still sitting in the bucket, still being billed. What's the most likely root cause, and where in the system would you look first?
2. Why does adding a CDN in front of your storage reduce egress cost, when the CDN itself is also serving bytes to the client? What has to be true (which metric) for it to actually save money?
3. Your orphan reaper finds a database record marked "ready" with no matching object in storage. Should it delete the database record automatically to "clean up," or do something else? Why?
4. You're asked to add content deduplication to cut storage costs. Your metrics show storage-at-rest is 2% of your monthly cloud bill and egress is 85%. Is dedup a good use of engineering time right now? What would you propose instead?
5. What's the difference between a lifecycle rule and a reaper job, and why do you need both instead of just one?

<details><summary>Answers</summary>

1. Almost certainly a deletion cascade gap: the delete endpoint deletes the database record but was never updated to also delete the derivatives (or even the original) in storage — likely because derivatives were added to the system after the delete endpoint was written. Look at the code path triggered by the delete action and check whether it references storage deletion at all, and whether it enumerates derivative keys or only the original.
2. The CDN serves repeat requests for the same object from its edge cache without going back to origin storage each time — so origin egress (the expensive, billed-per-byte leg from your storage provider) only happens on cache misses. This only saves money if the cache hit ratio is high; a CDN with a low hit ratio (e.g., because cache headers aren't set for long/immutable caching) still forwards most requests to origin and adds the CDN's own egress cost on top, potentially costing more, not less.
3. Alert a human rather than auto-deleting the database record. A "ready" record with no matching storage object usually means a real bug (a failed or partial delete, a race condition, a botched migration) that is currently serving a broken image or file to a user. Silently deleting the dangling reference hides the underlying bug instead of fixing it, and could also delete a record for a legitimate but transient replication delay in storage.
4. No — dedup only reduces storage-at-rest cost, and that's already a small fraction (2%) of the bill. The 85% egress cost is the actual lever; time is better spent on raising CDN cache hit ratio, checking whether cache headers are actually immutable/long-lived, verifying derivatives are appropriately sized for their contexts (not serving full-resolution originals where a thumbnail would do), and checking whether any misconfiguration is causing unnecessary origin round-trips.
5. A lifecycle rule is a proactive, provider-native policy that runs automatically based on simple conditions (age, access pattern) without your code being involved — reliable but limited to what the storage provider can express (mostly time-based rules on a single bucket/prefix). A reaper job is your own code that can check cross-system consistency (does this database record's object actually exist in storage? is this job stuck?) that no bucket-level policy can know about, because it requires comparing storage state against your application's database. You need both: lifecycle rules handle the simple, high-volume, "just clean this up after N days" cases cheaply and reliably; the reaper catches the cross-system inconsistencies and genuine bugs that only your application logic understands.

</details>

## TL;DR

- Upload happy-path (presign → validate → event → job → derivatives → serve) is maybe 60% of the work; lifecycle, cleanup, and cost are the other 40%, and they're what fails silently in production over months, not in a demo.
- **Deletion cascade**: deleting a database record does not delete the file — you must explicitly delete the original, every derivative, and purge CDN cache, and this logic rots easily when derivatives get added after the delete endpoint was written.
- **Lifecycle rules** (bucket-level, provider-native): auto-delete incomplete multipart uploads, auto-expire unpromoted quarantine objects, auto-transition cold originals to cheaper storage classes.
- **Orphan reaping**: a scheduled job that finds mismatches between your database and storage (and stuck pending jobs) that lifecycle rules can't catch — should alert on ambiguous cases, not silently self-heal by deleting them.
- **Cost is usually egress-dominated, not storage-dominated** — a CDN in front of storage is a cost control as much as a performance feature, and cache hit ratio is the metric that determines whether it's actually saving you money.
- **Dedup** only helps storage cost, not egress; needs reference counting; only worth building if storage-at-rest is genuinely your bottleneck.
- Watch storage *growth rate*, not just absolute size — a slope change is the earliest cheap signal that a delete cascade or reaper stopped working.
- Never do synchronous, blocking storage/CDN deletes in the request path — cascade deletes are async jobs, same reasoning as never buffering uploads through your app server.
