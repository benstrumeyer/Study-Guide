# Statelessness and Cattle, Not Pets
> Instances must be interchangeable and disposable — which means keeping no local state and pushing all state into backing services.

**Tier:** 3/10 - Novice | **Lesson handle:** `statelessness-cattle-not-pets`

## Intuition

Imagine two ranches. On one, every animal has a name. You know Bessie limps on her left leg, Daisy needs a special feed mix, and if one of them gets sick you nurse it back to health because it's irreplaceable — you know it individually and it matters which one it is. On the other ranch, the animals are numbered, not named. If #4,392 gets sick, you don't treat it — you replace it. No one animal is special, and the herd's output doesn't depend on any single member surviving the week.

That's the pets-vs-cattle metaphor, and it's the single most load-bearing idea in cloud-native architecture. A "pet" server is one you SSH into, patch by hand, and worry about losing — it has a name, an uptime you brag about, and state that lives nowhere else. A "cattle" server is one you never log into at all. It's identical to every other instance running the same code, it can die at any second, and nothing is lost when it does, because it never held anything that mattered in the first place.

The reason this matters isn't philosophical — it's mechanical. Orchestrators like Kubernetes, autoscalers, and managed load balancers all assume they can kill an instance and start a replacement without asking permission or waiting for a handoff. That assumption is only safe if the instance was cattle. The moment one instance holds something the system can't reconstruct — a session, an uploaded file, an in-memory cache the business logic silently depends on — the orchestrator's most basic move (kill it, replace it) becomes a data-loss event instead of a routine operation. Statelessness isn't a nice-to-have property of cloud-native services. It's the precondition that makes the entire orchestration model non-destructive.

## What's actually happening

"Stateless" doesn't mean the application has no state — a shopping cart, a user session, an uploaded PDF are all real state, and real applications need to remember things. What it means is that **no piece of state lives only on one instance's local disk or in one instance's local memory.** Every durable fact the application needs gets pushed out to a backing service — a database, an object store, a cache cluster, a message queue — that exists independently of any single compute instance and that every instance can reach identically.

Once you do that, a remarkable thing happens: every running instance of your service becomes interchangeable. Instance A and instance B have no divergent internal state, so a request routed to A produces the same result as the identical request routed to B. That interchangeability is what makes three cloud-native mechanisms possible at all:

- **Horizontal scaling.** You can add a tenth identical replica behind the load balancer with zero coordination, because it starts from the same "no local state" baseline as the other nine and immediately serves correct results.
- **Self-healing.** An orchestrator can kill an unhealthy instance and start a fresh one in its place, because the fresh one isn't missing anything the dead one had — everything that mattered was already in the backing services.
- **Rolling deploys.** You can replace instances one at a time with a new version without a maintenance window, because no instance is a single point of truth for anything.

Contrast this with the pets pattern: a server that keeps uploaded files on its own disk, or session data in its own process memory, or a write-ahead log that only it has seen. Kill that instance and you don't just lose compute capacity — you lose data, or you break every user whose session lived there. Scaling that service means either accepting that half your users get logged out depending on which instance they land on, or building sticky routing that pins each user to "their" instance — which quietly turns your fleet of cattle back into a fleet of pets, just with load-balancer configuration instead of a hostname.

The backing services that absorb state are themselves usually cloud-native and cluster-aware — a managed relational database, a Redis cluster, an object store like S3, a managed queue. They're built to be the durable, available thing so your compute layer doesn't have to be. This is the same idea as [the Twelve-Factor App's](./L02-twelve-factor-app.md) backing-services factor, but this lesson is about the *consequence* of that factor for how you're allowed to think about a running instance: as a fungible unit of compute, not a place.

One nuance worth naming precisely: statelessness is about *where durable state lives*, not about whether an instance ever holds anything in memory. A request handler can absolutely build up in-memory data structures while it processes a request — that's normal and fine. The rule is that nothing the *next* request or the *next user* depends on should exist only in that memory once the request finishes. If instance A crashes mid-request, the client retries and instance B should be able to pick it up from scratch using only what's in the backing services.

```mermaid
flowchart TD
    LB["Load Balancer"]
    A["Instance A<br/>(no local state)"]
    B["Instance B<br/>(no local state)"]
    C["Instance C<br/>(no local state)"]
    DB[("Database")]
    Cache[("Cache cluster")]
    Store[("Object store")]

    LB --> A
    LB --> B
    LB --> C
    A --> DB
    A --> Cache
    A --> Store
    B --> DB
    B --> Cache
    B --> Store
    C --> DB
    C --> Cache
    C --> Store
```
**Any instance can vanish and be replaced, because none of them is the only place that holds a fact.**

> **Common misconception:** "Stateless" means the app doesn't have a database, or doesn't remember anything about the user. In reality, cloud-native apps are usually *heavier* users of state than traditional ones — they just refuse to let any single compute instance be the sole custodian of it. The database, cache, and object store hold plenty of state; the instances running your code hold none that can't be lost without consequence.

## The workflow (copy this)

A practical checklist for auditing or designing a service for statelessness:

1. **List every place your service writes something down.** Local disk writes, in-memory maps/caches that persist across requests, temp files, log files written to the instance's own filesystem.
2. **For each one, ask: if this instance died right now, would that data be gone?** If yes, it's a statelessness violation waiting to happen.
3. **Classify what the data actually is:**
   - Durable business data (orders, user records) → belongs in a database.
   - Uploaded/generated files (images, PDFs, exports) → belongs in an object store.
   - Session/auth state → belongs in a shared cache (Redis) or, better, in a signed client-side token so there's no server-side session at all.
   - Ephemeral request-scoped scratch data → fine to keep in local memory, as long as it dies with the request and nothing downstream depends on it surviving.
   - Logs and metrics → shipped off-instance to a log/metrics backend, not left on local disk (this is the seed of [observability built in](./L09-observability-built-in.md)).
4. **Move each violation to its backing service**, and change the application code to read/write through that service instead of the local filesystem or process memory.
5. **Prove it with the kill test:** run two or more replicas behind a load balancer, drive some traffic, then kill one instance outright (not gracefully — `docker kill`, not `docker stop`, or a forced pod delete). If any in-flight user is broken, or any data is gone, you still have a pet.
6. **Repeat the kill test with instance count at 1, then scale to N.** Confirm a request to any replica produces identical results — that's your interchangeability check.

## Produce the artifact

Take an existing (or hypothetical) service and produce a short **statelessness audit table**. For every piece of state the service touches, name where it currently lives and where it *should* live if it's currently local.

| State | Currently lives | Should live | Violation? |
|---|---|---|---|
| User session | in-process memory map | Redis, or a signed JWT client-side | Yes |
| Uploaded profile photos | local `/uploads` disk folder | Object store (S3-compatible) | Yes |
| Order records | Postgres | Postgres | No |
| Per-request rate-limit counter | in-process counter | shared Redis counter | Yes |
| Request-scoped parsed form data | local variable in the handler | local variable in the handler | No (this is fine — it dies with the request) |

Then run the kill test described above and record the actual outcome (what broke, what didn't) — that observed result, not the table, is the real proof the service is stateless.

## Pitfalls

- **The sticky-session trap.** Load balancer configured to always route a given user to the same instance "to keep it simple." This makes the symptom disappear without fixing the disease — you've just built a fragile, hand-rolled pet-tracking system on top of your load balancer. The instance is still not disposable; you've only hidden that fact from yourself until a deploy or a crash exposes it.
- **The in-memory cache that quietly became load-bearing.** A cache started as a pure performance optimization (safe to lose) but over time some code path started treating a cache miss as "this doesn't exist" instead of "go fetch it again." That's state now, and it's local. Audit caches periodically for exactly this drift.
- **Local disk as a "temporary" convenience.** Writing uploaded files to local disk "just until we get around to S3" is one of the most common ways statelessness violations sneak into a codebase — it works fine in dev with one instance and quietly breaks the moment there are two.
- **Confusing statelessness with "no state anywhere."** Overcorrecting into refusing to cache anything or refusing to hold any request-scoped data in memory produces slow, contorted code for no safety benefit. The rule is about *durable, cross-request* state, not all state everywhere.
- **Forgetting that backing services need their own durability story.** Pushing state into a database or cache doesn't automatically make it safe — that backing service needs its own replication/backup strategy. Statelessness moves the *hard problem* to a smaller number of specialized places; it doesn't make the hard problem vanish.
- **Skipping the kill test.** Teams often *believe* a service is stateless because they designed it that way, then never verify it under an actual forced kill. Design intent and runtime reality drift, especially after months of feature work by people who didn't read this checklist.

## Terms used

- **Backing service** — an external, network-attached resource a service depends on (database, cache, queue, object store), swappable without code changes.
- **Cattle vs. pets** — the metaphor for disposable, interchangeable instances (cattle) versus individually-tended, irreplaceable ones (pets).
- **Session affinity / sticky sessions** — load-balancer routing that pins a client to the same instance across requests; a common symptom of hidden local state.
- **Kill test** — forcibly terminating a running instance (not a graceful stop) to verify no data or in-flight correctness is lost.
- **Object store** — a service for storing unstructured files (like S3) as an alternative to a local filesystem.

## Going deeper

- The Twelve-Factor App, factor VI (Processes) and factor IV (Backing Services) — the canonical source for treating processes as stateless and backing services as attached resources: https://12factor.net
- CNCF (Cloud Native Computing Foundation) — defines cloud-native systems partly by their use of "loosely coupled systems" that are "resilient, manageable, and observable," which presupposes disposable, stateless compute: https://www.cncf.io

## Check yourself

1. Why does an orchestrator's ability to kill and replace an instance depend on that instance being stateless?
2. Is it a statelessness violation for a request handler to build up data in local memory while processing a single request? Why or why not?
3. What's wrong with fixing a "user gets logged out on a different instance" bug by adding sticky sessions to the load balancer?
4. Name three categories of state and where each one belongs once pushed out of an instance.
5. What is the "kill test," and why is a *graceful* stop not a substitute for it?

<details>
<summary>Answers</summary>

1. Because killing and replacing only preserves correctness if nothing the system needs was uniquely held by that instance. If durable state lived only on that instance's disk or in its memory, killing it destroys data instead of just freeing compute — which is exactly the failure orchestrators are supposed to prevent, not cause.
2. No — request-scoped, in-memory data that's discarded when the request finishes (and that nothing else depends on surviving) isn't the kind of state statelessness rules are about. The rule targets durable, cross-request state that only one instance holds.
3. It hides the underlying problem instead of solving it. The instance is still not disposable — you've built a workaround that makes the fragility invisible until a deploy, autoscale event, or crash removes that specific instance and breaks every user pinned to it.
4. Examples: durable business data → database; uploaded/generated files → object store; session/auth state → shared cache or client-side signed token. (Ephemeral request-scoped data is the fourth category, and it's fine to leave local.)
5. The kill test is forcibly terminating a running instance (not a graceful shutdown) to verify that no data is lost and no in-flight user is broken. A graceful stop lets the process finish work, flush buffers, and hand off cleanly — it doesn't prove anything about what happens in a real crash, which is the failure mode statelessness is actually meant to survive.

</details>

## TL;DR

Cloud-native orchestration assumes instances can be killed and replaced at will — that assumption only holds if instances are "cattle," not "pets": interchangeable, disposable, and free of any local state that can't be lost without consequence. Achieve that by pushing every piece of durable state (business data, files, sessions) into backing services — databases, object stores, shared caches — and keeping compute instances themselves as pure, stateless executors of code. Request-scoped in-memory data is fine; anything that needs to survive past one request, or be visible to more than one instance, is not. Prove it, don't assume it: run the kill test.
