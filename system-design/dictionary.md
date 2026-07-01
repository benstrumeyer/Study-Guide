# System Design — From Requirements to Architecture — Dictionary

Every term used across all ten rungs of this guide, defined in plain English — your quick reference when a word stops you cold.

---

- **Access pattern**: The shape of the queries your application runs most — reads vs. writes, point lookups vs. range scans, single-row vs. multi-row fetches. Choosing the right store and index is almost entirely driven by knowing your dominant access pattern before you design anything else.

- **API contract**: The explicit agreement between a caller and a service — what endpoints or methods exist, what inputs they accept, what outputs they return, and what errors they can produce. A stable API contract lets the two sides evolve independently as long as neither breaks the agreed shape.

- **Application server**: The process that runs your business logic — it receives a parsed request, executes code (authentication, validation, computation, database calls), and produces a response. It is stateless by design in most modern architectures so that multiple copies can sit behind a load balancer without coordinating.

- **Asynchronous processing**: Work that is handed off to another process or system and completed later, rather than blocking the caller until it finishes. A user submitting a video upload gets an immediate acknowledgment; the actual transcoding happens asynchronously in the background.

- **Assumption**: A fact you are treating as true because you cannot verify it in the time available — for example, "I'm assuming peak traffic is ten times average." Good system design surfaces every assumption explicitly so reviewers can challenge the ones that matter most.

- **At-least-once**: A delivery guarantee where the system ensures a message is delivered a minimum of one time but may deliver it more than once on retries. Consumers must handle duplicate delivery gracefully, typically via idempotency.

- **At-most-once**: A delivery guarantee where the system fires a message once and never retries — the message may be lost but will never be duplicated. Appropriate only when occasional loss is acceptable and duplicates are worse than gaps.

- **Back-of-envelope estimation**: A rough arithmetic exercise — done in minutes, not hours — that converts a vague prompt into order-of-magnitude numbers for QPS, storage, and bandwidth. The goal is to catch wrong-by-a-thousand-times mistakes before committing to a design.

- **Backlog**: The queue of messages or tasks that have been produced but not yet consumed. A growing backlog signals that consumers are falling behind producers; left unchecked it causes memory pressure or unbounded lag.

- **B-tree**: The data structure most relational databases use for general-purpose indexes. It organizes keys in sorted order across a balanced tree of fixed-size pages, giving O(log n) lookup, O(log n) insert, and efficient range scans — at the cost of extra writes to maintain the tree structure on every mutation.

- **Bottleneck**: The single component whose throughput limits the throughput of the whole system. Every system has one bottleneck at any given load; good scaling work identifies it, relieves it, and then finds the next one.

- **Cache**: A fast, usually in-memory store that holds a copy of recently or frequently accessed data so the original (slower) source does not need to be hit on every request. A cache trades memory and staleness risk for reduced latency and reduced load on the backing store.

- **Cache-aside**: A caching pattern where the application checks the cache first, and on a miss fetches from the database and populates the cache itself before returning the result. The application owns cache population logic; the cache and database are never directly coupled.

- **Cache hit**: A cache lookup that finds the requested data already present and returns it without touching the backing store. A high hit rate is the primary measure of a cache's effectiveness.

- **Cache miss**: A cache lookup that finds no entry for the requested key, forcing a fetch from the slower backing store. Misses drive latency spikes and extra database load.

- **Cache stampede**: A failure mode where a popular cache entry expires and many concurrent requests all miss simultaneously, each racing to fetch from the database and repopulate. The sudden burst of backend requests can overwhelm the database; mitigated with probabilistic early expiration or a single-flight lock.

- **CAP theorem**: A theoretical result stating that a distributed system can guarantee at most two of three properties simultaneously: Consistency (every read sees the latest write), Availability (every request gets a non-error response), and Partition tolerance (the system continues operating despite network partitions). In practice, partitions happen, so real systems choose between consistency and availability when a partition occurs.

- **Capacity planning**: The discipline of estimating how much compute, storage, memory, and network a system needs to handle projected load — including headroom for peak spikes and growth — before you build or scale it.

- **Cardinality**: The number of distinct values a column or field can take. A high-cardinality column (e.g., user ID) is a good index candidate because it eliminates most rows per lookup. A low-cardinality column (e.g., boolean flag) makes a poor standalone index because it still leaves large fractions of the table to scan.

- **CDN (content delivery network)**: A geographically distributed network of edge servers that cache and serve static or cacheable content close to end users. A CDN reduces round-trip latency, offloads bandwidth from the origin server, and absorbs large traffic spikes for assets like images, videos, and JavaScript bundles.

- **Celebrity problem**: A hot-key scenario specific to partitioned or sharded systems where data about a very popular entity (a celebrity's posts, a viral item) all lands on one partition, overloading it while other partitions sit idle. Solved by special-casing hot keys — for example, pre-sharding a celebrity's fan-out or adding a dedicated cache layer.

- **Client**: The entity that initiates a request — a browser, mobile app, CLI tool, or another service. The client sends a request, waits for (or later polls for) a response, and uses the result to continue its work.

- **Collision**: In the context of ID generation, two independently generated IDs turning out to be identical. Collisions in primary keys corrupt data; good ID schemes (UUIDs, Snowflake IDs, etc.) make collisions astronomically unlikely or impossible.

- **Concurrency**: Multiple operations executing at overlapping times, either truly in parallel on multiple CPU cores or interleaved on a single core. Concurrency introduces races and ordering issues that must be controlled with locks, transactions, or idempotent design.

- **Consistent hashing**: A partitioning scheme where both data keys and server nodes are placed on a conceptual ring. Each key is owned by the nearest node clockwise on the ring. When a node is added or removed, only the keys adjacent to that node move — minimizing the resharding cost compared to simple modulo hashing.

- **Cross-shard query**: A query that must touch more than one partition to assemble its result — for example, a join or aggregation across shards. Cross-shard queries are slow, complex, and expensive; a good partition key choice minimizes how often they occur.

- **Daily active users (DAU)**: The number of distinct users who interact with the product on a given day. DAU is a foundational input for back-of-envelope estimates: multiply DAU by average actions per user to get a first-pass QPS.

- **Database**: A system designed to store, organize, and retrieve data durably. Databases enforce structure (schema or schemaless), support queries, and typically guarantee some form of durability so data survives crashes.

- **Deep-dive**: The portion of a system design session where you zoom in on the one or two hardest sub-problems — the feed ranking algorithm, the matching engine, the deduplication pipeline — and show you understand the details that make it hard. A good deep-dive demonstrates that you can move from high-level boxes to implementation-level tradeoffs.

- **Dedup key**: A unique identifier attached to a message or operation that allows a consumer or server to recognize and discard a duplicate attempt. The dedup key is the concrete mechanism for achieving idempotency in at-least-once delivery systems.

- **Deduplication**: The process of detecting and discarding duplicate messages, requests, or records. Deduplication is required whenever a system retries operations and the underlying action must not be applied twice.

- **Distributed transaction**: A transaction that spans multiple databases or services, requiring all participants to either commit or roll back together. Distributed transactions are expensive and complex; most systems avoid them by designing data boundaries so that the critical atomic operation fits within a single service or partition.

- **Document store**: A NoSQL database that stores data as self-describing documents (typically JSON or BSON), each with its own flexible structure. Document stores are well-suited for hierarchical or variable-shape data and for access patterns that fetch an entire entity by ID in one round trip.

- **Edge**: A server or point-of-presence located physically close to end users — in a CDN PoP, a carrier hotel, or a regional data center. Edge nodes serve cached content with minimal round-trip time and absorb traffic before it reaches the origin.

- **Effectively-once**: Delivery semantics where a message produces its intended effect exactly once even if it is delivered more than once — achieved by combining at-least-once delivery with idempotent consumers rather than by preventing all duplicate deliveries at the infrastructure level.

- **Eviction**: The process by which a cache removes entries to make room for new ones when it reaches capacity. Common eviction policies include LRU (least recently used), LFU (least frequently used), and random. The policy determines which entries are sacrificed when memory runs out.

- **Eventual consistency**: A consistency model where replicas are not guaranteed to agree at every instant, but are guaranteed to converge to the same state if writes stop. Reads may return stale data; the system accepts that temporary divergence in exchange for higher availability and lower latency.

- **Failover**: The process of automatically promoting a standby or replica to take over from a failed primary, so the system continues serving requests with minimal interruption. Failover time and data-loss window (RPO) are the key parameters to design around.

- **Fan-out-on-read**: A feed delivery strategy where a user's timeline is assembled at read time by fetching posts from all followed accounts and merging them. Writes are cheap; reads are expensive because they fan out across many accounts on every request.

- **Fan-out-on-write**: A feed delivery strategy where a post is pushed to the timelines of all followers at write time. Reads are fast (a single timeline fetch); writes are expensive for accounts with many followers.

- **Full table scan**: A query execution strategy that reads every row in a table to find the ones matching the predicate. Scans are O(n) in the number of rows and become unacceptably slow at scale; the existence of a scan in a hot query is usually a signal that an index is missing.

- **Functional requirement**: A statement of what the system must do — a feature or behavior the product must support (e.g., "users can post a photo"). Functional requirements define the system's capabilities.

- **Geohash**: A string encoding of a latitude/longitude pair that divides the globe into a hierarchical grid of cells. Nearby locations share a common prefix, so proximity queries become prefix lookups, making geohashes a simple way to index and search spatial data.

- **Geospatial index**: An index designed to efficiently answer location-based queries — "find all restaurants within 2 km of this point." Common implementations include geohashes, R-trees, and quadtrees.

- **Hash index**: An index that stores a hash of each key and maps it directly to the data location. Hash indexes give O(1) point lookups but cannot answer range queries because hashing destroys key order.

- **Hash partitioning**: A sharding strategy that assigns each record to a partition by applying a hash function to the partition key. Hash partitioning distributes load evenly and avoids range-based hot spots, but makes range queries that span many keys expensive.

- **High availability (HA)**: The property of a system that continues serving requests despite individual component failures — typically expressed as a target uptime percentage (e.g., 99.9%). HA is achieved through redundancy, replication, and automatic failover.

- **High-level design**: A diagram and brief narrative showing the major components of a system — services, stores, queues, CDN, load balancer — and how they connect, without yet diving into implementation details. A high-level design is the skeleton you fill in during a deep-dive.

- **Horizontal scaling**: Adding more machines to a tier rather than making the existing machine bigger. Horizontal scaling suits stateless services well; it requires careful thought for stateful services because data must be partitioned or replicated across the new nodes.

- **Hot key**: A cache or partition key that receives a disproportionately large share of traffic, causing a single node to become a bottleneck while others are underutilized. Hot keys arise naturally from skewed data (viral content, celebrity accounts) and require explicit handling.

- **Hot path**: The sequence of operations that runs on every user-facing request and therefore dominates latency. Optimizing the hot path — keeping it in-memory, minimizing round trips, eliminating synchronous I/O — has the highest leverage on user experience.

- **Hot spot**: A partition, shard, or node that receives far more load than its peers, typically because the partition key concentrates traffic. Hot spots are the signature failure mode of poor partitioning choices.

- **Hybrid fan-out**: A feed delivery strategy that uses fan-out-on-write for ordinary users and fan-out-on-read for celebrity or high-follower accounts. The hybrid avoids the write amplification of fanning out to millions of followers while keeping reads fast for the typical case.

- **ID generation**: The process of creating unique identifiers for new records. Requirements include uniqueness, some degree of ordering (for range queries and sorting), and scalability across distributed nodes without coordination overhead.

- **Idempotency**: The property of an operation that produces the same result whether executed once or many times. Idempotent operations are safe to retry, which is essential in distributed systems where at-least-once delivery is the practical guarantee.

- **Index**: A data structure maintained alongside a table or collection that lets the database locate rows matching a condition without reading the entire dataset. Indexes trade write overhead and storage for read speed.

- **Invalidation**: The act of removing or marking stale a cache entry when the underlying data changes, so that subsequent reads fetch fresh data. Invalidation is the hardest problem in caching because it requires the cache to know about writes that may happen anywhere in the system.

- **Join**: A relational operation that combines rows from two or more tables based on a matching condition. Joins are powerful but expensive at scale; heavily joined schemas often motivate denormalization or migration to a document store.

- **Key-value store**: A database that stores data as opaque values addressed by a unique key, with no built-in structure beyond that key. Key-value stores are extremely fast for point lookups and highly scalable, but they offer no query language beyond "get by key."

- **Latency**: The time elapsed between a request being sent and a response being received. Latency is perceived directly by users and is a primary non-functional target; it is distinct from throughput, which measures how many requests complete per unit time.

- **Latency numbers**: A set of rough, order-of-magnitude benchmarks — L1 cache access, RAM access, SSD read, network round trip, disk seek — that every system designer should know intuitively. These numbers anchor back-of-envelope reasoning about what is fast and what is slow.

- **Leaderless replication**: A replication topology with no designated primary; any replica can accept writes. Clients write to and read from multiple replicas using quorum rules (e.g., write to W nodes, read from R nodes where W + R > total replicas) to achieve configurable consistency.

- **Least-connections**: A load balancing algorithm that routes each new request to the backend with the fewest active connections at that moment. It adapts better than round-robin when request durations vary widely.

- **Leader/follower**: See Primary/replica. A replication topology where one node (leader/primary) accepts all writes and propagates changes to one or more followers (replicas) that serve reads.

- **Log (message log)**: An append-only, ordered sequence of records — the fundamental data structure underlying message queues and event streaming systems. The log retains messages for a configurable retention window so consumers can read from any offset, replay history, or catch up after downtime.

- **Logarithmic vs. linear**: A comparison of algorithmic complexity. Logarithmic (O(log n)) operations — like B-tree lookups — grow very slowly with data size. Linear (O(n)) operations — like full table scans — grow proportionally with data size and become impractical at millions or billions of rows.

- **LRU (least recently used)**: A cache eviction policy that removes the entry that was accessed least recently when the cache is full. LRU works well when recency is a good proxy for future usefulness, which is true for many workloads.

- **Matching**: In the context of a ride-hailing or marketplace system, the algorithm that pairs supply (drivers, sellers) with demand (riders, buyers) according to proximity, availability, and business rules. Matching is a canonical hard sub-problem that typically requires a geospatial index and low-latency state.

- **Message queue**: A middleware component that decouples producers (which write messages) from consumers (which read and process them), allowing each to operate at its own pace. Message queues absorb traffic spikes, enable asynchronous processing, and provide a buffer for retry.

- **Monotonic reads**: A consistency guarantee that ensures if a client reads a value, any subsequent read by the same client will return the same value or a newer one — it will never see an older version. Monotonic reads prevent confusing time-travel effects for a single user session.

- **Multi-leader replication**: A replication topology where more than one node can accept writes. Multi-leader setups improve write availability and can reduce write latency across data centers, but they introduce write conflicts that must be detected and resolved.

- **Network**: The communication infrastructure — wires, switches, routers, protocols — over which clients, servers, and services send messages to each other. Network latency and bandwidth are physical constraints that every distributed system designer must account for.

- **Non-functional requirement (NFR)**: A constraint on how the system performs rather than what it does — latency targets, availability SLAs, throughput floors, consistency guarantees, security requirements. NFRs drive architectural choices; ignoring them produces a system that technically works but fails in production.

- **Non-goal**: An explicit statement of what the system will not do or does not need to support. Non-goals bound scope, prevent scope creep, and signal to reviewers that you made a deliberate choice rather than forgetting a feature.

- **NoSQL**: A broad umbrella for databases that do not use the relational model and SQL as their primary interface. The category includes key-value stores, document stores, wide-column stores, and graph databases — each optimized for different access patterns.

- **Normalization**: The process of organizing a relational schema to eliminate data redundancy by decomposing tables so that each fact is stored once. Normalized schemas reduce write anomalies and storage but require joins for reads; heavy read workloads often accept some denormalization.

- **Ordering**: The guarantee about the sequence in which messages or events are delivered to a consumer. Strict global ordering is expensive; most systems provide per-key or per-partition ordering, which is sufficient for most use cases and much cheaper to achieve.

- **Origin**: In a CDN architecture, the authoritative server that holds the canonical copy of content and is contacted by edge nodes on a cache miss. The origin should be shielded from direct end-user traffic; the CDN takes the load.

- **Outbox pattern**: A technique for reliably publishing events alongside a database write without a distributed transaction. The service writes both its business record and the event-to-publish into the same local database transaction (to an "outbox" table); a separate relay process reads the outbox and publishes to the message queue, guaranteeing at-least-once delivery.

- **Over-engineering**: Building more complexity, flexibility, or scale than the current problem requires. Over-engineering wastes time, increases maintenance burden, and often produces systems that are harder to debug than simpler alternatives. Naming it explicitly in a design review signals architectural maturity.

- **PACELC**: An extension of the CAP theorem that adds the latency-consistency tradeoff for normal (non-partition) operation: during a Partition, choose between Availability and Consistency; Else (normally), choose between Latency and Consistency. PACELC is a more complete framework for classifying real database tradeoffs.

- **Partition (network)**: A situation where a network failure splits a distributed system into two or more groups that cannot communicate with each other. Partitions are the P in CAP; any distributed system must decide what to do when a partition occurs.

- **Partition key**: The field (or combination of fields) used to decide which shard or partition a record belongs to. The partition key is the single most consequential choice in a sharded design — it determines load distribution, query routing, and whether hot spots will form.

- **Partitioning**: The act of dividing a dataset across multiple nodes or storage units so that each node holds a subset of the data. Partitioning is the mechanism that lets a system scale beyond what a single machine can store or serve.

- **Peak load**: The highest traffic rate the system must handle, typically the worst-case spike during a special event, daily rush hour, or viral moment. Capacity planning must provision for peak load, not just average load.

- **Powers of two**: A mental shortcut for capacity planning: knowing that 2^10 ≈ 1 thousand, 2^20 ≈ 1 million, 2^30 ≈ 1 billion, and 2^40 ≈ 1 trillion makes byte and count arithmetic fast and intuitive during back-of-envelope estimation.

- **Primary key**: A column or set of columns that uniquely identifies each row in a table. Most storage engines physically sort data by primary key, making primary-key lookups fast; choosing a poor primary key (e.g., a random UUID in a write-heavy table) can cause write hot spots.

- **Primary/replica**: A replication topology where one node (the primary or leader) accepts writes and streams changes to one or more replicas (followers) that serve reads. The primary is the source of truth; replicas improve read throughput and provide standby capacity for failover.

- **Producer**: A service or process that creates and publishes messages to a queue or log. The producer does not know or care which consumer will process the message or when.

- **QPS (queries per second)**: The rate at which a system receives requests. QPS is the primary unit for sizing compute capacity; a common back-of-envelope step is deriving peak QPS from DAU and average daily actions per user.

- **Quadtree**: A spatial data structure that recursively subdivides a two-dimensional space into four quadrants. Quadtrees are used for proximity queries — each level of the tree narrows the search area — and can adapt to data density by subdividing only populated cells.

- **Query planner**: The component of a database engine that, given a SQL query, chooses the execution strategy — which indexes to use, which join algorithm to apply, in what order to access tables. Understanding the query planner helps you write queries and design schemas that produce efficient plans.

- **Range partitioning**: A sharding strategy that assigns each record to a partition based on where its key falls within defined ranges (e.g., user IDs 1–1 M go to shard 1, 1 M–2 M to shard 2). Range partitioning supports range scans efficiently but is prone to hot spots if writes are skewed toward one range.

- **Rate limiting**: Enforcing a maximum number of requests a client or user can make within a time window. Rate limiting protects services from abuse, prevents a single noisy neighbor from exhausting resources, and is a standard component of any public-facing API.

- **Read:write ratio**: The proportion of read requests to write requests in a workload. A heavily read-skewed ratio (e.g., 100:1) favors caching and read replicas; a write-heavy ratio pushes toward write-optimized storage engines and careful index management.

- **Read-through**: A caching pattern where the cache itself is responsible for fetching from the backing store on a miss, transparently to the application. The application always reads from the cache; the cache handles population.

- **Read-your-writes**: A consistency guarantee that ensures a client who just performed a write will see that write reflected in any subsequent read from that client. It prevents the jarring experience of submitting a post and then not seeing it in your own feed.

- **Rebalancing**: The process of redistributing data across shards or nodes after adding or removing capacity. Rebalancing is necessary to restore even load distribution; the challenge is doing it without downtime or excessive data movement.

- **Redirect**: An HTTP response (typically a 301 or 302 status code) that tells the client to fetch the resource from a different URL. URL shorteners work by storing a mapping from short code to long URL and responding to short-URL requests with a redirect.

- **Relational database**: A database that organizes data into tables of rows and columns, enforces relationships through foreign keys, and exposes a SQL query interface. Relational databases provide strong consistency, expressive queries, and joins — at the cost of schema rigidity and horizontal scalability constraints.

- **Replication**: The act of maintaining copies of the same data on multiple nodes. Replication serves two purposes: read scalability (more nodes can serve reads) and fault tolerance (if one node fails, another still has the data).

- **Replication lag**: The delay between a write being committed on the primary and that write becoming visible on a replica. Lag is caused by network delay and processing time; it means reads from replicas may return stale data.

- **Request**: A message sent from a client to a server asking it to perform some action or return some data. A request carries a method, a target resource, optional headers, and an optional body.

- **Resharding**: A more disruptive form of rebalancing where the number of shards changes — typically because the system has grown beyond its original capacity. Resharding requires remapping all keys to new shard assignments and migrating data, which is why the initial choice of partition strategy matters so much.

- **Response**: The message a server sends back to a client after processing a request. A response carries a status code, headers, and an optional body with the requested data or error information.

- **Revisit condition**: A pre-agreed trigger that should prompt re-evaluating a design decision — for example, "revisit sharding when writes exceed 50k QPS" or "revisit the fan-out strategy when any account exceeds 10 M followers." Naming revisit conditions demonstrates that you understand the limits of your current design.

- **Round-robin**: A load balancing algorithm that distributes requests to backends in a fixed rotating sequence, giving each backend an equal share of requests. Round-robin is simple and works well when requests are roughly equal in cost and backends are homogeneous.

- **Schema**: The formal description of a dataset's structure — table names, column names, data types, constraints, and relationships. Relational databases enforce a schema at write time; document and key-value stores may be schema-on-read or schemaless.

- **Secondary index**: An index on a field other than the primary key, allowing efficient lookups by that field. Secondary indexes slow down writes (because the index must be updated on every mutation) and consume extra storage, but they are essential for queries on non-primary-key columns.

- **Server**: A process or machine that listens for incoming requests, processes them, and returns responses. In distributed systems, "server" is context-dependent — an application server handles business logic, a database server handles data persistence, and so on.

- **Session store**: A fast, usually in-memory store (often Redis) that holds user session data — authentication tokens, shopping cart contents — so that any application server in a stateless tier can serve any request from any user without local state.

- **Sharding**: A synonym for horizontal partitioning — splitting a dataset across multiple database nodes so that each node owns a subset of the data. Sharding is the primary way to scale a database beyond the limits of a single machine.

- **Single point of failure (SPOF)**: A component whose failure causes the entire system to become unavailable. Identifying and eliminating SPOFs — by adding redundancy and automatic failover — is a core concern of high-availability design.

- **Scope**: The bounded set of features, users, and behaviors the system is being designed to support. Defining scope early prevents the design from expanding indefinitely and lets you make concrete tradeoff decisions.

- **Staleness**: The degree to which cached or replicated data lags behind the authoritative source. Every caching or replication decision implicitly accepts some maximum staleness; making that acceptance explicit is a sign of design rigor.

- **Stateless**: A service that holds no per-request or per-user state in local memory between requests. Stateless services can be scaled horizontally without coordination — any instance can handle any request — because all persistent state lives in a shared external store.

- **Storage estimate**: A back-of-envelope calculation of how many bytes a system needs to store, derived from the number of entities, size per entity, retention period, and replication factor. Storage estimates reveal whether a system fits on one machine, a handful of servers, or requires a distributed store.

- **Storage overhead**: The extra disk space consumed by an index, a replica, or a data structure above and beyond the raw data itself. Indexes always cost storage; the question is whether the query speed-up is worth it.

- **Strong consistency**: A consistency model where every read returns the most recently committed write, as if there were only one copy of the data. Strong consistency simplifies application logic but requires coordination across replicas, which adds latency and reduces availability.

- **Timeline**: In the context of a social feed, the ordered list of posts a user sees when they open the app. Timelines can be materialized (pre-computed and stored) via fan-out-on-write, or assembled on the fly via fan-out-on-read.

- **Throughput**: The number of requests or operations a system completes per unit of time. Throughput and latency are related but distinct: a system can have high throughput (many requests per second) while still having high latency (each request takes a long time) if requests are processed in parallel.

- **TTL (time to live)**: A duration after which a cache entry, a DNS record, or a session token is automatically considered expired and eligible for eviction or refresh. TTL is the simplest form of cache invalidation — it bounds staleness without requiring the writer to notify the cache.

- **Transaction**: A group of database operations that execute as an atomic unit — either all succeed and are committed, or all fail and are rolled back. Transactions enforce the ACID properties (Atomicity, Consistency, Isolation, Durability) that prevent partial updates from corrupting data.

- **Tradeoff**: An explicit acknowledgment that gaining one property (e.g., consistency) costs another (e.g., availability or latency). Every design decision is a tradeoff; naming them — rather than pretending a choice is purely beneficial — is the hallmark of a senior engineer.

- **URL shortener**: A service that maps a long URL to a short, human-friendly code and responds to requests for the short code with an HTTP redirect to the long URL. URL shorteners are a classic introductory system design problem because they illustrate ID generation, key-value storage, and redirect mechanics simply.

- **Vertical scaling**: Making a single machine bigger — more CPU, more RAM, faster disks. Vertical scaling is simple (no code changes required) but has a hard ceiling at the largest available machine size and creates a single point of failure.

- **Write amplification**: The phenomenon where a single logical write to a database triggers multiple physical writes — to the primary data file, to one or more indexes, to the write-ahead log, and to replicas. Indexes and replication both increase write amplification; high write-amplification workloads demand careful index pruning.

- **Write-behind (write-back)**: A caching pattern where the application writes to the cache and the cache asynchronously flushes to the backing store later. Write-behind improves write latency but risks data loss if the cache node fails before flushing.

- **Write-through**: A caching pattern where every write goes to both the cache and the backing store synchronously before the write is acknowledged. Write-through keeps the cache consistent with the store but adds write latency compared to writing only to the store.
