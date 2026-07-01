# Caching & Invalidation — Speed Without Lying — Dictionary

Every term used across all ten lessons of this guide, defined in plain English and listed roughly alphabetically.

---

- **Availability**: The property of a system that continues to respond to requests even during partial failures. Caching can improve availability by serving stale data when the origin is temporarily unreachable, trading correctness for liveness.

- **Application cache**: A cache that lives inside the application process itself — typically a hash map or in-memory data structure. Fast because there is no network hop, but private to one process instance and lost on restart.

- **Browser cache**: Storage built into the web browser that saves HTTP responses (HTML, CSS, JS, images) so they can be reused without a network request. Controlled primarily by `Cache-Control` headers sent by the server.

- **Cache**: A faster copy of data stored closer to the consumer than the original source. Its sole purpose is to reduce the cost — time, compute, or money — of repeated access to slower storage.

- **Cache-aside** (lazy loading): A pattern where the application code is responsible for all cache interactions. On a read, the app checks the cache; on a miss it reads the origin and writes the result into the cache itself. The cache is populated only as data is actually requested.

- **Cache coherence**: The property that all caches in a distributed system agree on the same value for a given key at the same time. Full coherence is expensive or impossible across regions; most systems accept bounded staleness instead.

- **Cache-Control**: An HTTP response (and request) header that instructs browsers and intermediate caches how to store and serve a response. Composed of directives such as `max-age`, `no-cache`, `private`, and `stale-while-revalidate`.

- **Cache hit**: The event where a requested key is found in the cache with a valid, unexpired value. The caller gets the fast copy without reaching the origin.

- **Cache key**: The identifier used to look up a cached entry. In HTTP caching the key is typically the request URL plus selected headers (e.g., `Accept-Encoding`). In application caches it is whatever string you construct to represent a unique query.

- **Cache miss**: The event where a requested key is not found in the cache — either it was never stored, it has expired, or it was evicted. The caller must fall through to the origin to get the value.

- **Cache stampede**: See *Thundering herd*. A stampede specifically refers to the burst of origin requests caused by a single popular key expiring under concurrent load.

- **CAP theorem**: A theoretical result stating that a distributed system can guarantee at most two of three properties simultaneously: Consistency, Availability, and Partition tolerance. Under a network partition, a system must choose between serving possibly stale data (availability) or refusing to respond (consistency).

- **CDN** (Content Delivery Network): A geographically distributed network of servers — called edge nodes or points of presence — that cache and serve content close to end users. CDNs reduce latency and origin load for static and cacheable dynamic content.

- **Cold-start**: The state when a cache has no valid entries, typically after a deployment, a full purge, or a restart. Every request is a miss, sending a surge of traffic to the origin.

- **Consistency**: In the context of caching, the degree to which a cached value reflects the current state of the source of truth. Strong consistency means the cache never serves an outdated value; eventual consistency means it will converge to the correct value after some bounded delay.

- **Consistency spectrum**: A continuum from strong consistency (reads always reflect the latest write) through read-your-writes and monotonic reads down to eventual consistency (stale reads allowed, convergence guaranteed later). Caching decisions should be made with an explicit position on this spectrum in mind.

- **Content-hashed filename**: A technique where the filename of a static asset (e.g., `app.a3f9c1.js`) includes a hash of its contents. Because the URL changes whenever the content changes, the asset can be cached forever with a very long `max-age`; invalidation is implicit through URL change rather than cache purge.

- **Convergence**: The eventual state where all replicas or caches arrive at the same value after all updates have propagated. A system is convergent if, given no new writes, all nodes will eventually agree.

- **CRDT** (Conflict-free Replicated Data Type): A data structure designed so that concurrent updates from multiple nodes can always be merged without conflict, producing a deterministic result regardless of order. CRDTs achieve convergence without coordination, at the cost of restricting what operations are expressible.

- **Cross-user leak**: A cache bug where one user's private or personalized data is served to a different user. Typically caused by caching a response that varies per user under a shared cache key. Prevented by marking responses `private` and ensuring user-specific data is never stored in a shared cache.

- **Database buffer pool**: The in-memory cache maintained by a relational database engine that holds recently accessed data pages. Queries served from the buffer pool avoid disk I/O and are substantially faster; this cache is managed entirely by the database, not by application code.

- **Divergence**: The state where two caches or replicas hold different values for the same key. Some divergence is normal and expected in eventually-consistent systems; the question is how wide the window is and whether it is bounded.

- **Durability**: The guarantee that a committed write will survive failures such as crashes or power loss. Write-behind caching improves write throughput by acknowledging writes before they reach durable storage, which trades durability for speed.

- **Edge cache**: A cache located at a CDN edge node, geographically close to the end user. It is the first layer of a multi-tier cache chain and has the lowest latency for cache hits.

- **Edge node**: A single server or cluster within a CDN's network, located in a specific geographic region. Edge nodes serve cached content to nearby users and forward misses to an origin shield or directly to the origin.

- **Edge-only purge**: A cache invalidation that removes a key from all edge nodes but leaves it intact in the origin shield and any deeper caches. Faster and cheaper than a full purge; appropriate when only the outermost layer needs refreshing.

- **Event-based invalidation**: A strategy where the cache is invalidated in response to a specific domain event — a database write, a webhook, a message queue event — rather than waiting for a TTL to expire. More precise than time-based invalidation but requires the event source to be wired to the cache layer.

- **Eviction**: The removal of an entry from the cache to free space for new entries. Eviction is distinct from expiration: an entry may be evicted before its TTL expires if the cache is full.

- **Eviction policy**: The algorithm a cache uses to decide which entries to remove when it is full. Common policies include LRU (least-recently-used), LFU (least-frequently-used), and random eviction.

- **Eventual consistency**: A consistency model in which a cache or replica is allowed to serve stale data, with the guarantee that it will eventually reflect all committed writes given sufficient time and no new updates.

- **Freshness-vs-speed trade-off**: The core tension of caching: a longer TTL means faster responses and less origin load, but users may see older data; a shorter TTL means fresher data but more cache misses. Every cache decision is a deliberate position on this trade-off.

- **Full purge**: A cache invalidation that removes a key from every layer of the cache hierarchy — edge nodes, origin shield, and any intermediate caches. Ensures global consistency but is slower and more expensive than edge-only purge.

- **G-Counter**: A specific CRDT that models a counter that can only be incremented. Each node maintains its own count; the global value is the sum of all node counts. G-Counters converge automatically because merging is a simple max-per-node operation.

- **High cardinality**: The property of a cache key space that has many distinct values — for example, one key per user ID, or per product ID, per time bucket. High cardinality means the cache stores many distinct entries and individual entries are accessed less frequently, reducing hit rate for any given key.

- **Hit rate**: The fraction of cache lookups that result in a cache hit, expressed as a percentage. A higher hit rate means more requests are served from the fast copy and fewer reach the origin. Hit rate is the primary metric for cache effectiveness.

- **Hot key**: A cache key that receives a disproportionately large share of requests — for example, the entry for a trending product or a viral post. Hot keys are especially vulnerable to stampede on expiration and can overwhelm a single cache node.

- **In-process cache**: A cache that runs in the same process as the application, holding data in local memory. Zero network latency but invisible to other processes and lost on restart. Also called an application cache or local cache.

- **Invalidate-on-write**: A write strategy where the corresponding cache entry is deleted (rather than updated) whenever the underlying data changes. The cache is repopulated lazily on the next read. Simpler and safer than update-on-write because it avoids race conditions between the write and the cache update.

- **Invalidation**: The act of marking or removing a cache entry as no longer valid. Invalidation is how caching systems stop lying — it is the mechanism that eventually reconciles the cache with the source of truth.

- **Jitter**: A small random offset added to TTL values to prevent many keys from expiring at exactly the same moment. Without jitter, synchronized expiration can cause correlated stampedes; jitter spreads the expiration load over time.

- **Key/value store**: A data store whose entire interface is `set(key, value)` and `get(key)`. Redis is the most widely used networked key/value store for caching; in-process dictionaries are key/value stores as well.

- **Last-Write-Wins (LWW)**: A conflict-resolution strategy where the most recent write — determined by a timestamp or logical clock — is treated as the authoritative value. Simple to implement but can silently discard writes if clocks are skewed or writes arrive out of order.

- **LRU (Least-Recently-Used)**: An eviction policy that removes the entry that has gone the longest without being accessed. Based on the assumption that recently used data is more likely to be needed again soon.

- **max-age**: A `Cache-Control` directive specifying how many seconds a response may be stored and reused by a browser or private cache before it is considered stale. For example, `max-age=3600` allows reuse for one hour.

- **Memoization**: The simplest form of caching: store the return value of a function call keyed by its inputs, and return the stored value on subsequent identical calls without re-executing the function. Memoization lives in process memory and is naturally scoped to a single function.

- **Multi-region**: A deployment topology where an application runs in multiple geographic data centers simultaneously. Multi-region caching is the hardest tier because caches in different regions cannot coordinate per-read without incurring cross-region latency.

- **Multi-tier caching**: An architecture that stacks multiple cache layers between the user and the origin — for example: browser cache → CDN edge → origin shield → Redis → database buffer pool. Each tier serves the request if it has a valid copy, pushing cache hits as far forward (close to the user) as possible.

- **Negative caching**: Caching the fact that a lookup returned no result — storing a "not found" entry to prevent repeated expensive queries for data that does not exist. Without it, a missing key causes a cache miss on every request and the origin is queried repeatedly for nothing.

- **Negative TTL**: The TTL assigned to a negative cache entry. Usually shorter than positive TTLs because the absence of data is more likely to change (data gets created) than its presence.

- **no-cache**: A `Cache-Control` directive meaning the response may be stored, but must be revalidated with the origin server before it is served again. Despite the name it does not prevent caching; it mandates freshness checks.

- **no-store**: A `Cache-Control` directive meaning the response must not be stored in any cache at all — not in a browser cache, not in a CDN. Used for sensitive data such as bank account pages or authentication tokens.

- **Normalization** (cache key normalization): The process of canonicalizing a request before computing its cache key — for example, sorting query parameters, stripping irrelevant headers, lowercasing the URL. Without normalization, semantically identical requests generate different keys, fragmenting the cache and reducing hit rate.

- **Origin**: The authoritative backend service or database that holds the source of truth. When a cache misses, the request falls through to the origin to fetch the real value.

- **Origin shield**: An intermediate caching layer positioned between CDN edge nodes and the origin server. Edge misses are forwarded to the shield rather than directly to the origin; if the shield has the response, the origin is spared. Also called a mid-tier cache or reverse proxy cache.

- **Out-of-process cache**: A cache that runs as a separate process or network service, shared by multiple application instances. Redis is the canonical example. Slower than in-process due to network I/O, but shared and durable across restarts.

- **Partition tolerance**: In the CAP theorem, the ability of a system to continue operating correctly even when network partitions prevent some nodes from communicating. Almost all distributed systems must tolerate partitions, so the real choice is between consistency and availability during a partition.

- **Personalization**: Serving different content to different users based on their identity, preferences, or session state. Personalized responses must never be stored in a shared cache (CDN or reverse proxy) because doing so risks a cross-user leak. Achieved at the edge by combining a shared cached shell with user-specific data fetched separately.

- **Probabilistic early recomputation** (PER): A technique for preventing stampedes where each cache read, as the entry approaches expiration, probabilistically triggers a background refresh before the TTL actually expires. The probability of triggering a refresh increases as the TTL decreases, spreading recomputation over time without a hard expiry cliff.

- **private**: A `Cache-Control` directive indicating the response is specific to a single user and must not be stored in a shared cache such as a CDN or reverse proxy. Browsers may still cache it locally.

- **public**: A `Cache-Control` directive indicating the response may be stored by any cache — browsers, CDNs, and reverse proxies alike. Required for a response to be stored by shared caches even if it was served over an authenticated connection.

- **Query cache**: A cache that stores the results of database queries, keyed by the query string and parameters. Reduces database load for repeated identical queries but is tricky to invalidate correctly when underlying data changes.

- **Read path**: The sequence of components a read request travels through — from the application, through each cache tier, to the origin — and back. Optimizing the read path means maximizing cache hits at the earliest (cheapest) tier.

- **Read-through**: A caching pattern where the cache itself is responsible for loading from the origin on a miss. The application always reads from the cache; on a miss the cache fetches and stores the value transparently before returning it. Simpler application code but requires a smart cache layer.

- **Read-your-writes**: A consistency guarantee that a client will always see its own most recent write, even if reads and writes hit different servers. Caches that sit in front of read replicas can violate this guarantee unless the application routes post-write reads to the primary or synchronously invalidates the relevant cache entries.

- **Recompute lock**: A distributed lock (or local mutex) used to ensure that only one request recomputes a cache value after a miss while all other requests for the same key wait. Prevents stampede by serializing origin calls for a hot key.

- **Redis**: A widely used open-source in-memory data store that functions as a networked key/value cache and data structure server. Supports TTL-based expiration, atomic operations, pub/sub, and a variety of data structures, making it a standard building block for out-of-process caches.

- **Replica**: A copy of a database that replicates writes from the primary. Replicas are often used to scale reads, but they lag behind the primary by some amount (replication lag), meaning reads from a replica can return stale data.

- **Replication gossip**: A protocol where nodes periodically exchange state with a subset of peers rather than broadcasting to all nodes at once. Used in distributed caches and databases to propagate updates across a cluster without a central coordinator. Eventual consistency is a natural consequence of gossip-based replication.

- **Replication lag**: The delay between when a write is committed on the primary and when it is visible on a replica. In systems with caching in front of replicas, replication lag compounds cache staleness.

- **Request coalescing** (request collapsing): A technique where multiple concurrent cache misses for the same key are collapsed into a single upstream request. All waiting requests receive the same response once the origin replies, rather than each firing an independent origin call. Directly addresses the thundering herd problem.

- **Scope**: The boundary within which a cache is shared. A browser cache is scoped to one user's browser; an in-process cache is scoped to one server process; Redis is scoped to all processes that share the Redis instance; a CDN is scoped to all users in a geographic region.

- **Session pinning**: A technique where requests from a given user are routed to the same backend server (or read from the primary) for a short window after a write. Ensures read-your-writes without requiring synchronous cache invalidation.

- **Single-flight**: An implementation of request coalescing that deduplicates in-flight requests for the same key within a single process. When multiple goroutines (or threads) simultaneously miss on the same key, only one executes the origin fetch; the rest wait for and share its result.

- **s-maxage**: A `Cache-Control` directive that overrides `max-age` specifically for shared caches (CDNs and reverse proxies). Browsers respect `max-age` while CDNs respect `s-maxage`, allowing different TTLs for private and shared caching of the same response.

- **Source of truth**: The authoritative store where data ultimately lives and is definitively correct — usually a primary database. Caches derive their values from the source of truth; the source of truth is what the cache must never contradict for longer than the system's acceptable staleness window.

- **Staleness**: The condition of a cache entry that no longer matches the current value in the source of truth. All caches that use TTLs are staleness-bounded rather than stale-free; the design question is how much staleness is acceptable for a given data class.

- **stale-while-revalidate**: A `Cache-Control` directive (and a general caching pattern) that allows a cache to serve an expired entry immediately while simultaneously fetching a fresh copy in the background. Users never wait for revalidation; they see the stale response on this request and the fresh response on the next.

- **Strong consistency**: The guarantee that every read reflects the most recent committed write. Achieving strong consistency across a cache and its origin requires synchronous invalidation or read-through with no TTL, both of which reduce the performance benefit of caching.

- **Synchronous invalidation**: Invalidating cache entries as part of the same transaction or request that performs the write, before the write response is returned. Ensures read-your-writes but adds latency to writes and requires careful error handling if the cache invalidation itself fails.

- **Tag-based invalidation**: A strategy where cache entries are labeled with one or more logical tags (e.g., `product:42`, `category:shoes`). When data changes, all entries bearing the relevant tag are invalidated together in a single operation, regardless of their individual keys. Precise and scalable for complex dependency graphs.

- **Tag index**: A data structure (typically a set per tag stored in Redis or a similar store) that maps a tag to the collection of cache keys bearing that tag. Required to implement tag-based invalidation: when a tag is invalidated, the index is consulted to find every affected key.

- **Thundering herd**: A failure pattern in which a large number of requests simultaneously reach the origin because a popular cache key expired. The flood of origin requests can overwhelm the database or backend, potentially cascading into broader failures. Also called a cache stampede.

- **Time-based invalidation**: A strategy where cache entries expire automatically after a fixed TTL. Requires no explicit invalidation logic, but staleness is guaranteed up to the full TTL window even when the underlying data changes immediately after a write.

- **TTL (time-to-live)**: The duration for which a cache entry is considered valid. After the TTL elapses the entry is expired; the next read will be a miss. TTL is the primary tool for bounding staleness in time-based invalidation.

- **Update-on-write**: A write strategy where the cache entry is immediately updated to the new value whenever the underlying data changes, rather than being deleted. Keeps the cache populated and avoids a miss on the next read, but introduces a race condition: a concurrent read-then-write can overwrite the fresh value with a stale one.

- **Warm-up / pre-fill**: The process of proactively loading anticipated cache entries before they are requested — the opposite of lazy loading. Used to avoid cold-start miss storms after deployments or purges by seeding the cache before live traffic arrives.

- **Wildcard / prefix purge**: A bulk invalidation that removes all cache entries whose keys match a given pattern or share a common prefix (e.g., all keys beginning with `user:123:`). More targeted than a full cache flush but broader than single-key invalidation.

- **Write-behind / write-back**: A write strategy where the application writes to the cache immediately and the cache asynchronously persists the write to the origin in the background. Provides the lowest write latency but risks data loss if the cache fails before the async write completes.

- **Write-through**: A write strategy where every write goes simultaneously to both the cache and the origin before the write is acknowledged to the caller. Keeps the cache consistent with the origin at the cost of higher write latency.
