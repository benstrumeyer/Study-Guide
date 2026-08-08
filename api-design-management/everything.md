Api Design Management. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design-management/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design-management/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design-management/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design-management/high-level-lesson.md)
5. [Api Lifecycle Overview](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design-management/lessons/L01-api-lifecycle-overview.md)
6. [Gateway Architecture](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design-management/lessons/L02-gateway-architecture.md)
7. [Authn Authz At The Edge](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design-management/lessons/L03-authn-authz-at-the-edge.md)
8. [Rate Limiting Quotas](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design-management/lessons/L04-rate-limiting-quotas.md)
9. [Versioning Deprecation](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design-management/lessons/L05-versioning-deprecation.md)
10. [Observability Analytics](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design-management/lessons/L06-observability-analytics.md)
11. [Developer Portal Catalog](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design-management/lessons/L07-developer-portal-catalog.md)
12. [Traffic Management Resilience](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design-management/lessons/L08-traffic-management-resilience.md)
13. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design-management/debug.md)
14. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design-management/tools.md)
15. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design-management/dictionary.md)


Part 1. Index.

API Design & Management.

The ladder.
API lifecycle overview, The six lifecycle stages as a loop, and the control plane / data plane split that underlies all of them.
Gateway architecture, The gateway as one reverse proxy door running an ordered nine stage pipeline, plus north south vs east west topology and per stage fail open/fail closed policy.
AuthN & AuthZ at the edge, Identity vs permission, 401 vs 403, the credential ladder, the four JWT checks, local verify vs introspection, and capability tokens against the confused deputy problem.
Rate limiting & quotas, Short term protection vs long term business governance, the four counting algorithms, the distributed shared counter trap, and the 429 response contract.
Versioning & deprecation, The version state machine, three boundary styles, the translation layer to one canonical model, the breaking/non breaking table as a CI gate, and machine actionable sunset headers.
Observability & analytics, Metrics, logs and traces as three distinct questions used in sequence; RED with p99, correlation IDs, business analytics vs operational monitoring, and SLO error budgets.
Developer portal & catalog, The spec as single source of truth so every artifact regenerates and nothing drifts; design first vs code first, consumer facing portal vs governance facing catalog, and the onboarding funnel.
Traffic management & resilience, Progressive delivery (canary, blue green, feature flags) plus the resilience quartet, load shedding, and why retries require idempotency.

Reference.
Rubric, rate yourself
Concepts, the route up
Dictionary, every term


Part 2. Rubric.

API Design & Management, Rubric.

Rate yourself by what you can produce and defend in front of a running gateway, not by whether you've heard the words. API management is the practice of running an API as a product through its whole life, design, publish, secure, observe, version, deprecate, and every level below is a set of observable moves. The eight levels map one to one onto the eight lessons in this guide, in order. Be honest: inflating a score here means you'll keep shipping endpoints that work on your machine and fall over the moment someone else depends on them.

Each level carries a stuck signal, the honest symptom of being between that level and the next.

Stuck signals.

Honest symptoms of sitting between two levels. If one of these describes you, the level named is the one to work, not the one after it.
Between 1 and 2, You can list the six stages but can't say which component enforces which. Management still sounds like a process diagram rather than a piece of running infrastructure, and you'd have no answer for where a policy change physically lands.
Between 2 and 3, You can draw the pipeline but you'd order it by convenience. If asked why authentication precedes rate limiting you reach for "that's how it's done" instead of "you can't count a client's requests before you know which client it is," and your failure policy is one blanket setting for the whole gateway.
Between 3 and 4, You check that a token is valid and stop there. You verify the signature and maybe expiry, skip aud, and your authorization is "the request had a token" rather than "this identity may do this specific thing." 401 and 403 come out of your handlers roughly interchangeably.
Between 4 and 5, Your limiter works on one instance and quietly multiplies behind a load balancer, or it rejects with a bare and no headers, so clients hammer blindly and make overload worse. You can name the algorithms but pick one by familiarity rather than from the requirement.
Between 5 and 6, You ship v2 and hope v1 dies. You have no dated runway, no machine readable successor pointer, and no way to answer "is it safe to remove v1?" except by removing it and waiting for complaints. Breaking change classification lives in reviewers' heads instead of in CI.
Between 6 and 7, You have dashboards but debug by guessing. No correlation ID crosses hops, so a slow request is grep and pray; you watch means instead of p99; and you can't answer which consumers depend on which endpoints, which is exactly the question versioning and capacity planning both need.
Between 7 and 8, Your docs are hand written beside the code and have already drifted, or the API exists but onboarding requires a human. You can't say who owns a given API or what depends on it, so every change is a blind blast radius.
Past 8, You have canaries and circuit breakers wired but no idempotency guarantee underneath the retry policy, so your resilience layer is quietly capable of double charging. Or you shed load by falling over rather than by choosing what to drop.


Part 3. Concepts.

API Design & Management, Concepts.

The route up. Eight rungs, one per lesson, each naming a concept Cluster and giving a concrete Handle, a small deliverable that forces the thinking rather than letting you nod along. Work them in order.

The throughline: an API is a product you run, not a thing you ship. Designing the contract is the blueprint; management is the twenty years afterward with tenants inside. The single structure that makes management tractable is the control plane / data plane split, a slowly changing registry of routes, policies and specs that configures a fast per request proxy, and almost every rung below is either something the control plane holds or something the data plane enforces.

Why this order and not another: rungs 1 and 2 build the place where everything else happens, you cannot enforce a policy until you know where policy is enforced. Rungs 3 and 4 are the two gates that must run in that order, because a per client quota is meaningless without a client identity. Rung 5 is the first rung about time rather than a single request, and it is the first that genuinely needs the earlier machinery. Rung 6 is deliberately placed after versioning even though it feels foundational, because observability's management payoff, knowing who still calls the old version, only becomes urgent once you're versioning. Rung 7 turns the whole thing into a product surface. Rung 8 is last because progressive delivery and auto rollback are unbuildable without the metrics of rung 6 and the routing of rung 2, and its retry policy is only safe on top of design guarantees you already hold.

Rung 1, API Lifecycle Overview.

Cluster: An API as a product with a life, and the two planes that run it
becomes L01

Six stages, design, publish, secure, observe, version, deprecate, and they form a loop, not a line, because cutting a new version re enters design and production usage feeds back into the contract. Design is the blueprint and is covered in the sibling design course; management picks up at the moment that contract meets real consumers.

Underneath all six sits the structural idea the rest of the guide leans on: the control plane, route registry, policies, published specs, changed rarely by humans or CI, configures the data plane, the gateway proxy on the hot path. That split is why a rate limit policy can change without redeploying the proxy, and why the proxy stays fast by never running management logic inline. It is also an org design answer: platform teams own the control plane, service teams own their routes and specs and SLOs, security owns the policy the gateway enforces. The gateway is the one place all three responsibilities physically meet.

Handle: Take one endpoint you own and write a one page lifecycle map for it. For each of the six stages, name what exists today, what doesn't, and which team would own it. Then classify every artifact you listed as control plane or data plane.

Rung 2, Gateway Architecture.

Cluster: One door, one ordered pipeline
becomes L02

A gateway is a reverse proxy running an ordered pipeline, so auth, rate limiting and logging happen once at the door instead of N times inside N services. The order is not arbitrary, it is a security and efficiency gradient: reject the cheapest to reject, most dangerous requests first, and only spend a backend call on what survives every gate.

Three orderings carry the whole argument: authenticate before rate limiting, because per client quotas need an identity, flip them and an anonymous flood eats a real client's quota; rate limit before proxying, because shielding the upstream is the entire point; log last, so the record holds the real status code and latency instead of a guess.

Two shape decisions live here. Traffic taxonomy: north south traffic crosses a trust boundary and is guarded by one central gateway; east west service to service traffic at scale is governed by a service mesh, the same pipeline concepts applied as a sidecar proxy beside every instance. One lobby versus a guard on every floor. And fail open versus fail closed is per stage, not global: auth fails closed because you never admit unauthenticated traffic just because a dependency blipped, while the quota stage fails open because serving briefly unmetered beats taking the API down.

Handle: Implement (or read closely) a gateway route that runs the nine stages in order, then deliberately break it: move the rate limit check before authentication and describe concretely what an anonymous flood now does to a paying client's quota. Then write your fail open/fail closed policy stage by stage, with a one line justification each.

Rung 3, AuthN & AuthZ at the Edge.

Cluster: Identity is not permission
becomes L03

Authentication proves who is calling; authorization decides what they may do. A valid token is identity, not permission, and conflating the two is the classic edge security bug, the one where a logged in user reads someone else's record because the code asked "are you authenticated?" and forgot "are you authorized for this row?" The status codes carry the distinction: 401 is "I don't know who you are," 403 is "I know and you're not allowed."

The credential mechanisms run weakest to strongest, a static API key, then an OAuth2/JWT signed token carrying identity and scopes and expiry, then a capability token, then mTLS where both sides present certificates. JWT validation at the gateway is four checks, each stopping a specific attack: signature (forged tokens), exp (replay of old tokens), aud (a token stolen from one service replayed at another), iss (a rogue issuer). The aud check is the skipped one, and skipping it is what turns a leak anywhere into a leak everywhere. The validation strategy is a genuine tradeoff, local verification is one CPU check and scales trivially but can't revoke instantly; introspection revokes instantly but puts a network hop on every request; the common middle ground is local verify plus short expiry plus a revocation list for emergencies.

Capability tokens deserve their own beat because they invert the model. Instead of "here's who I am, go check a permissions table," the token is the authority, an unforgeable grant to one action on one resource, with nothing beyond it.

That is how the confused deputy problem gets sidestepped: a privileged middleman can't be tricked into misusing authority it was never handed. Even a fully compromised client can't reach the other room. Contrast a broad scope covering every session, where one leak exposes all of them. Meanwhile, edge authorization stays coarse, the gateway does the cheap scope gate, and fine grained "is this yours?" checks stay in the service that owns the data.

Handle: Probe each of the four JWT checks in isolation against a real endpoint, send an expired token, a wrong audience token, a token from an untrusted issuer, and a valid token missing the required scope, and record the exact status code each produces. Then take one broad scope grant in your system and redesign it as a capability narrowed to a single resource.

Rung 4, Rate Limiting & Quotas.

Cluster: Two time horizons, one counting machine
becomes L04

Rate limiting protects in the short term ("no more than 10 per second"); quotas govern the long term ("100k per month"). Same machinery, different horizon and different purpose, one shields the system from bursts, the other serves fairness, capacity planning and monetization. This rung sits after authentication for the reason rung 2 already established: you must know who before you can count their requests.

Four canonical algorithms, each fixing the previous one's flaw. Fixed window counts per clock minute and has the boundary burst hole, 100 requests at the end of one window plus 100 at the start of the next is 200 in two seconds, technically compliant. Sliding window looks back exactly N seconds from now, so there's no boundary to game. Token bucket refills a pool at a fixed rate and is deliberately burst friendly: idle time banks capacity. Leaky bucket drains a queue at a constant rate, smoothing output to protect a fragile upstream. The picking rule follows from the requirement, not from habit.

The scaling trap is distributed enforcement: three gateway instances each holding an in memory counter of 10/s let a client do 30/s while every instance believes it's enforcing the limit. The fix is one shared store, canonically a Redis sorted set per client, score being a timestamp and member a per request nonce, with prune, insert and count pipelined into a single round trip.

And the response contract matters as much as the algorithm: plus plus the limit/remaining/reset headers let a well behaved client self throttle before it gets rejected. An API that drops requests silently forces every client to guess and retry blindly, which makes overload worse. Tiering is where this meets the business, the same sliding window, keyed by the plan looked up from the control plane registry.

Handle: Implement a sliding window limiter backed by a shared store, then flood it past its limit and watch the window drain and refill in the store itself. Emit the full header set on the rejection. Finally, run two instances behind a splitter and prove the shared counter holds the total limit rather than multiplying it.

Rung 5, Versioning & Deprecation.

Cluster: You cannot un ship a contract
becomes L05

Once a client reads a field, its shape is a promise. Evolution therefore means running old and new side by side behind a version boundary and retiring the old on a dated, posted runway. Every version walks the same state machine, and management is largely the discipline of moving versions through it deliberately rather than letting them drift.

Three ways to express the boundary, URL prefix, a version header, content negotiation, and through the management lens the question is how easily the gateway routes on each. URL prefix usually wins operationally because the router matches on path without parsing anything, even though a purist objects that a URL should identify a resource rather than a representation.

Underneath any boundary sits the translation layer, the thing that stops "we versioned" from rotting into "we run two databases": each version's shape maps through an adapter to one canonical model over one store, and reads run the mapping in reverse. What makes this survivable is knowing breaking versus non breaking cold, removing or renaming a field, narrowing a type, adding a required input, tightening validation, or changing an error code's meaning all break; adding optional fields, new endpoints, widened types and optional query params are safe in place. A contract test in CI diffs the proposed schema against the published one and blocks the deploy when a breaking rule matches.

Deprecation becomes machine actionable through headers on every deprecated response: when it was deprecated, when it stops responding, and a link to the successor version. That turns "someday" into a runway a consumer's own tooling can act on. The last piece is consumer migration tracking, which is exactly why the next rung exists.

Handle: Pick a change you want to make to a live endpoint and classify it against the breaking rules. If it breaks, write the full sunset plan: the boundary you'd use, the adapter mapping both shapes to one canonical model, the three deprecation headers with real dates, and the evidence you'd require before removal.

Rung 6, Observability & Analytics.

Cluster: You cannot manage what you cannot see
becomes L06

Three pillars, three different questions. Metrics are cheap aggregate numbers over time and answer how much / how often, but are blind to any single request's story. Logs are discrete timestamped events answering what happened here, full detail, expensive at volume, no trend view. Traces follow one request across every hop and answer where the time went, the only view that spans services. Each is useless for the others' job, which is why the debugging loop uses them in sequence: an alert fires on a metric, you open the trace for a failing request and it points at the guilty hop, you read that hop's log line and find the root cause.

For a request driven API the metric shortlist is RED, rate, errors, and duration as a distribution, never a mean. A 50ms mean with a 3s p99 means one user in a hundred is having a terrible time and your dashboard is hiding them.

The glue that makes cross hop debugging possible is a correlation ID stamped at the gateway and propagated downstream, so every log line and span carries it and one search returns the whole request. Without it, debugging is grep and pray. Distributed tracing formalizes this: each hop emits a span sharing the trace ID, and the spans assemble into a waterfall where the hop that ate the latency is obvious at a glance.

The management layer adds a distinction pure operators miss: API analytics are business facing, which consumers call which endpoints how often, feeding capacity planning, deprecation tracking, usage based billing and product decisions, while operational monitoring is health facing: error rates, latency, saturation, alerts, incident response. The gateway produces both for free, because every request already passes through it. Finally, SLIs, SLOs and an error budget turn all of it into a contract: spend the budget deliberately on risky changes while it holds, freeze when it's exhausted, and reliability becomes a number a team manages rather than a vibe.

Handle: Take one slow or flaky path and debug it in the prescribed order, find the metric that should have alerted, pull a trace for a bad request and identify the hop, then read that hop's log line. If any step is impossible, that's your gap: add the correlation ID, the p99 panel, or the structured log field, then define one SLO and its error budget for the path.

Rung 7, Developer Portal & Catalog.

Cluster: An API nobody can find is functionally unshipped
becomes L07

The load bearing idea is the spec as single source of truth. One OpenAPI file for REST, or AsyncAPI for event and streaming surfaces, describes every path, parameter and response shape, and everything else regenerates from it: reference docs, the try it console, typed client SDKs, a mock server consumers can build against before you're finished, the gateway's request validation config, and the CI contract lint. Change the spec once and every artifact follows.

The payoff is no drift. The single most trust destroying API defect is documentation that says one thing while the API does another, and generating the docs from the same spec the gateway validates against makes that defect structurally impossible rather than merely discouraged.

This forces a workflow choice. Design first writes the spec before any code and reviews the contract with consumers, best for public and partner APIs, because the contract review is the governance gate where breaking changes get caught before code exists. Code first generates the spec from annotated code and is faster for internal APIs where you own both ends and the contract isn't a negotiated commitment.

Portal and catalog are twins with different jobs. The portal is consumer facing, docs, console, self serve keys, onboarding guides, and optimizes time to first successful call; it is the storefront. The catalog is governance facing, a searchable inventory of every API with owner, version state, SLOs, dependencies and spec, and answers "does an API for this already exist?" (killing duplicate builds) and "what breaks if I change this?" (impact analysis). Onboarding itself is a funnel you can measure step by step, and the north star metric is time to first successful call.

Handle: Take one endpoint and generate at least three artifacts from its single spec file, docs, a mock server, and either a typed client or the gateway's validation config. Then register it in a catalog entry with owner, version state and SLO, and time yourself going from "cold developer landing on the docs" to a first successful call. Whatever step ate the most time is the one to fix.

Rung 8, Traffic Management & Resilience.

Cluster: Roll out change safely, survive failure gracefully
becomes L08

Two jobs the gateway is uniquely positioned to do, and both are traffic shaping problems. Progressive delivery means never flipping all traffic to new code at once: a canary routes a small slice to the new version while watching its error and latency, ramping only if the metrics hold and auto rolling back the moment they don't; blue green keeps two full environments and flips all traffic at once but can flip back instantly; feature flags decouple deploy from release entirely, shipping code dark and enabling it per cohort with no redeploy.

The resilience quartet works as a set, not a menu. A timeout caps how long you wait, because without one a single slow upstream hangs every caller and the hang cascades. Retry with backoff and jitter handles transient failures, the jitter matters because without it every failed client retries in lockstep and the synchronized herd re crushes the recovering service. A circuit breaker stops calling a dead dependency after N consecutive failures so callers fail fast instead of piling up. A bulkhead isolates resource pools per dependency so one saturated dependency can't drain the pool everything else needs. The breaker is the centerpiece and is a small state machine worth being able to write from memory.

When demand genuinely exceeds capacity, the honest responses are load shedding, deliberately dropping the lowest value traffic so 80% of users are served well instead of 100% badly, and graceful degradation, serving a cached or partial result rather than an error page.

And the thread back to design closes the loop the guide opened with: retries are only safe when the operation is idempotent. Auto retrying a bare write can double charge or double create, so the resilience layer and the idempotency key pattern are the same conversation, you can only turn on aggressive retries once the operations underneath are safe to repeat.

Handle: Harden one write path with all four resilience mechanisms and verify each independently: force a slow dependency and confirm the timeout fires, kill it entirely and watch the breaker go open then half open then closed, and confirm your retries ride an idempotency guarantee by replaying the same request and checking nothing duplicated. Then canary a change behind a metric you'd actually roll back on, and name the traffic you'd shed first under overload.

Where to go next.
Rubric, rate yourself level by level against the same eight rungs, with the honest signal for each stuck point.
High level lesson, the whole arc in one continuous read.
Tools, the concrete tooling behind each rung.
Debug, failure symptoms and how to chase them down.


Part 4. High Level Lesson.

API Management, the full course.

API design shapes the contract: which nouns exist, which verbs act on them, what every outcome looks like. API management is everything that happens to that contract once it's real and other people depend on it, publishing it so they can find it, securing it at the front door, protecting it from abuse, evolving it without breaking anyone, watching it in production, and eventually retiring it on a schedule instead of by surprise. Design is the blueprint; management is running the building for years with tenants inside. This course builds that discipline in eight levels, each anchored to the lifecycle stage it governs, and each carried by diagrams because management is fundamentally about topology and flow, where requests enter, what they pass through, who owns which piece, and how state moves over time.

This folder is the operational sibling of the course. Design taught you to build a correct endpoint; this teaches you to run a fleet of them as a governed product. If you did the design course, Level 9 there (the gateway PoC) is the seed that this whole course grows out of.

How to use this lesson. Read top to bottom once for the lifecycle arc, the levels follow a request's journey and an API's life, so each builds on the last. Every level has a diagram (Mermaid first, ASCII fallback beneath) plus prose that fully stands on its own, so nothing is lost if you're listening rather than looking. Then treat it as a reference: open the matching leaf file  for the deep dive on any single stage.

The 8 Level Map.

Level 1, API lifecycle overview.

Concepts: the API as product mindset; the six lifecycle stages (design, publish, secure, observe, version, deprecate) as a loop rather than a line; the control plane vs data plane split; who owns each stage.

Teaching. The single mental shift that separates management from design is treating an API as a product with a lifecycle, not a feature you ship once. A product has a launch, a growing user base you don't control, a support burden, versions, and eventually a sunset. Every management practice in this course is one stage of that lifecycle.

The stages form a loop, not a straight line, because you re enter design every time you version:

A second structural idea that runs through the whole course is the control plane vs data plane split. The data plane is the hot path, the gateway proxying live requests to services, millions of times a second, where latency is everything. The control plane is the management brain, the registry of routes, the policy definitions, the rate limit configs, the published specs, updated rarely, by humans or CI. Every management platform (Kong, Apigee, AWS API Gateway, Envoy/Istio) is architecturally a control plane that configures a fast data plane. Keeping them separate is why you can change a rate limit policy without redeploying the proxy, and why the proxy stays fast by never doing management logic inline.

Ownership matters because "API management" at staff level is partly an org design answer: platform/infra teams typically own the gateway and portal (the control plane), individual service teams own their routes and specs, and security owns the auth policy, the gateway is where those three responsibilities meet at one enforced choke point.

Prove it: Draw your own product's request path end to end, client becomes DNS becomes gateway becomes auth becomes rate limit becomes service becomes database, and for each hop, name which lifecycle stage governs it and which team owns the config. If you can't name the owner, you've found a governance gap.

Level 2, Gateway architecture.

Concepts: the gateway as reverse proxy ingress; the ordered request pipeline (terminate TLS becomes route becomes authenticate becomes authorize becomes rate limit becomes transform becomes proxy becomes transform response becomes log); north south vs east west traffic; the sidecar/service mesh variant; fail open vs fail closed per stage.

Teaching. A gateway is a reverse proxy that every request passes through before reaching any service, so that cross cutting concerns are implemented once at the door instead of N times inside N services. The heart of it is an ordered pipeline, the order is not arbitrary, it's a security and efficiency gradient: reject the cheapest to reject, most dangerous requests first.

Why this order: you authenticate before rate limiting because per client quotas need a client identity; you rate limit before proxying because the whole point is to shield the upstream from load; you log last so the record includes the real outcome. Getting the order wrong is a real bug, rate limiting before auth, for instance, lets an anonymous flood consume a legitimate client's quota.

North south vs east west is the traffic taxonomy that decides gateway shape. North south is traffic crossing the trust boundary, outside clients hitting your edge, and that's what a classic API gateway guards. East west is service to service traffic inside the boundary, and at scale that's governed by a service mesh (Envoy sidecars, Istio) where a proxy rides alongside every service instance rather than sitting at one central door. Same pipeline concepts (auth, retries, observability), different topology: centralized door vs distributed sidecars.

A per stage design decision that recurs everywhere: fail open vs fail closed. If the rate limit store (Redis) is unreachable, do you reject all traffic (fail closed, safe but self inflicted outage) or let it through unmetered (fail open, available but unprotected)? The mature answer is per stage: fail closed on auth (never let unauthenticated traffic through just because a dependency is down) and fail open on the non critical quota check (better to serve unmetered briefly than to take down the whole API because Redis blipped).

Prove it: Take the Fastify gateway pattern from the design course's L09 and list its pipeline stages in order; for each, decide fail open or fail closed and justify it in one sentence. The auth stage should be the one you refuse to compromise on.

Level 3, AuthN & AuthZ at the edge.

Concepts: authentication (who are you) vs authorization (what may you do); API keys vs OAuth2 bearer/JWT vs mTLS vs capability tokens; JWT validation at the gateway (signature, exp, aud, iss); scopes and audience; token introspection vs local verification; the confused deputy problem.

Teaching. Two different questions live at the front door and conflating them is the classic mistake. Authentication answers who is calling, it verifies identity. Authorization answers what this caller is allowed to do, it checks permission. A valid token proves identity; it does not by itself grant access to a specific resource.

The common credential mechanisms, from simplest to strongest:

At the gateway, JWT validation is the workhorse and it's four checks, not one: verify the signature against the issuer's public key (proves the token wasn't forged), check exp (not expired), check aud (this token was minted for this API, not some other service, skipping aud is how a token stolen from service A gets replayed against service B), and check iss (issued by a trusted authority). Doing this locally at the gateway via the issuer's published key is fast and needs no network call per request; the alternative, introspection, calls the auth server to validate each token, slower but allows instant revocation. That's the core tradeoff: local JWT verification is fast but a token stays valid until it expires; introspection is a round trip but revocable immediately.

Capability tokens deserve special attention because they invert the usual model: instead of "here's who I am, now check a permissions table," a capability token is the permission, an unforgeable reference that grants exactly one action on one resource, with no ambient authority beyond it. This is the model behind sandboxed iframe designs and per room access grants: you hand a client a token that lets it join room 42's live stream and nothing else, so even a fully compromised client can't reach room 43. It sidesteps the confused deputy problem, where a privileged intermediary is tricked into misusing its authority on behalf of a caller, because the token carries only the narrow authority the caller was actually granted.

Authorization at the edge usually means scope checking: the JWT carries and the gateway rejects a call to a write route if the write scope is absent, coarse grained gatekeeping done centrally, with fine grained row level checks left to the service that owns the data.

Prove it: For a live dial testing session, sketch how a capability token scoped to one room prevents a leaked token from touching another room, and contrast it with a broad JWT scope where the same leak exposes every session. Name which check (aud, exp, scope) stops which attack.

Level 4, Rate limiting & quotas.

Concepts: rate limiting (short term burst protection) vs quotas (long term fair use accounting); token bucket vs leaky bucket vs fixed window vs sliding window; per key dimensions (per IP, per client, per endpoint); distributed rate limiting via Redis; + + headers; tiering by plan.

Teaching. Two related but distinct protections. Rate limiting guards the short term, "no more than 10 requests per second", and exists to protect the system from bursts and abuse. Quotas govern the long term, "100,000 requests per month on the free tier", and exist for business fairness and monetization. Same enforcement machinery, different time horizon and purpose.

The four canonical algorithms, and the flaw each fixes:

The practical picks: token bucket when you want to allow controlled bursts (an idle client should be able to spend saved up capacity); sliding window when you want strict trailing window fairness with no boundary loophole; leaky bucket when you need a constant downstream rate regardless of arrival spikes (protecting a fragile upstream). Fixed window is the naive baseline you upgrade away from because of the boundary burst flaw.

At scale, rate limiting must be distributed, if you run five gateway instances, a per instance counter lets a client do 5 no the limit by spreading requests across instances. The fix is a shared store, canonically Redis: a sorted set per client (score = timestamp, member = nonce), pruned and counted in one pipelined round trip so the check costs a single network hop shared across all instances.

The response contract matters as much as the algorithm: a throttled request gets with (when to try again) and the / / headers (the draft standard) so a well behaved client can self throttle before getting rejected. An API that just drops requests without these headers forces every client to guess.

Tiering is where rate limiting meets the business: free tier gets 10 req/s and 100k/month, pro gets 100 req/s and 10M/month, enterprise is custom, the same sliding window machinery keyed by the client's plan, looked up from the control plane registry.

Prove it: Pick token bucket vs sliding window for two scenarios, (a) a public read API where occasional bursts are fine, (b) a partner write API that must never exceed a fragile upstream's throughput, and justify each. Then explain why a per instance in memory counter silently fails behind a load balancer.

Level 5, Versioning & deprecation.

Concepts: why you can't un ship a contract; version boundary strategies (URL prefix, header, content negotiation); the translation layer pattern; breaking vs non breaking changes; the deprecation runway (Deprecation/Sunset/Link headers, RFC 8594); consumer migration tracking.

Teaching. The premise of the whole level: you cannot un deploy a contract. The moment a client reads a field, that field's shape is a promise, and you usually can't force update every client at once (mobile apps on old builds, third party integrations you don't control). So evolution means keeping the old shape alive behind a version boundary while new clients adopt the new one.

The management view of versioning is a state machine per version, every version walks the same path:

The three ways to express the boundary each have tradeoffs: URL prefix  is unambiguous, trivially routable at the gateway, easy to read in logs, the most common choice; version header  keeps URLs clean but every client must remember the header and the router must inspect it; content negotiation  is the HTTP purist option (what GitHub's API does) but verbose. From a management standpoint, URL prefix wins most often precisely because the gateway can route on path alone without parsing headers.

Underneath any boundary sits the translation layer: both versions share one data store, and the old version's handlers adapt old shaped input into the canonical model on the way in and back out on the way out, this is what stops "we versioned" from decaying into "we now maintain two divergent databases."

The management discipline that makes versioning survivable is knowing breaking vs non breaking cold: removing a field, renaming a field, narrowing a type, adding a required request field, or tightening validation are all breaking; adding an optional field, adding a new endpoint, or widening a type are safe. A contract test in CI diffs the proposed schema against the published one and blocks the deploy if any breaking rule matches, the same gate the design course's Level 8 built.

Deprecation becomes machine actionable through three response headers on every deprecated version response: (when it was deprecated), (RFC 8594, when it stops responding, parseable so monitoring can auto alert as the date nears), and (a pointer to the replacement). Together they turn "we're removing this someday" into a dated runway a client's own tooling can act on. The final management piece is migration tracking, the gateway's analytics tell you who is still calling v1, so you can reach out to the last 3 integrations by name instead of guessing whether it's safe to flip the switch.

Prove it: Lay out a sunset for a v1 endpoint: the announcement, the runway length, the exact headers on every v1 response, and how you'd use gateway analytics to confirm the last consumer migrated before removal. Explain why removing a field is breaking but adding an optional one is not.

Level 6, Observability & analytics.

Concepts: the three pillars (metrics, logs, traces) and what each answers; the RED method (Rate, Errors, Duration) for request driven services; structured logging + correlation IDs; distributed tracing across the gateway becomes service becomes DB path; API analytics (usage by consumer/endpoint) vs operational monitoring; SLIs/SLOs/error budgets at the API layer.

Teaching. You cannot manage what you cannot see, and the three pillars answer three different questions. Metrics are cheap aggregate numbers over time, "how many 500s in the last 5 minutes", great for dashboards and alerts, useless for explaining one specific failure. Logs are discrete timestamped events, "request X from client Y failed validation on field Z", great for detail, expensive at volume. Traces follow one request across every hop, gateway becomes auth becomes service becomes database, showing where the 400ms actually went. You need all three; each is blind where the others see.

For a request driven API the metric shortlist is the RED method: Rate (requests/sec), Errors (failed requests/sec), Duration (latency distribution, track p50/p95/p99, never just the mean, because the mean hides the tail where your worst served users live). RED gives you the health of any endpoint in three numbers.

The glue that makes cross hop debugging possible is a correlation ID (a.k.a. trace ID): the gateway stamps every incoming request with a unique ID, passes it downstream in a header, and every log line and trace span carries it, so you can pull every record for one request across every service with one search. Without it, debugging a distributed failure is grep and pray. Distributed tracing (OpenTelemetry is the standard) formalizes this: each hop emits a span with the shared trace ID, and the spans assemble into a waterfall showing exactly which hop was slow.

The management layer adds a distinction operators miss: API analytics (business facing, which consumers call which endpoints how often, for capacity planning, deprecation tracking, and billing) versus operational monitoring (health facing, error rates, latency, saturation). The gateway is uniquely positioned to produce both because every request already passes through it.

Finally, SLIs/SLOs/error budgets turn observability into a management contract. An SLI is a measured indicator (e.g. the fraction of requests served under 200ms). An SLO is the target (99.9% of requests under 200ms over 30 days). The gap between 100% and the SLO is the error budget, the amount of failure you're allowed, spent deliberately on risk (ship faster) or conserved (freeze changes when it's exhausted). This is what makes "reliability" a number a team can manage rather than a vibe.

Prove it: For your dial testing SSE stream, name one metric, one log event, and one trace you'd want when a client reports lag, and state the RED numbers you'd alert on. Then write one SLO for the results streaming path and describe what spending its error budget would let you do.

Level 7, Developer portal & catalog.

Concepts: the spec (OpenAPI/AsyncAPI) as the single source of truth; the developer portal (docs, try it console, key self service); the API catalog/registry for discovery and governance; spec driven workflow (design first vs code first); onboarding as a funnel; internal vs external portals.

Teaching. An API nobody can find or figure out is functionally not shipped. The developer portal is the product surface of your API, where a developer discovers it, reads the reference, tries a call in the browser, and self serves a key without emailing anyone. The thing that makes a good portal maintainable is that it's generated from the spec as single source of truth, not hand written.

The payoff of one source of truth is no drift: change the spec and the docs, the try it console, the generated SDKs, the mock server, and the gateway's request validation config all regenerate from it. The failure mode this prevents is the docs saying one thing while the API does another, the single most common and most trust destroying API defect.

This drives the design first vs code first choice. Design first writes the OpenAPI spec before any code, reviews the contract with consumers, then generates server stubs, best for public/partner APIs where the contract is a negotiated commitment. Code first generates the spec from annotated code, faster for internal APIs where you control both ends. Management heavy orgs lean design first because the contract review is the governance gate.

The API catalog (or registry) is the portal's governance twin: a searchable inventory of every API in the org, who owns it, its version state, its SLOs, its spec. It answers "does an API for this already exist?" (preventing duplicate builds) and "what depends on this if I change it?" (impact analysis). At scale this is how you avoid forty teams building forty slightly different user services.

Onboarding is worth seeing as a funnel you can measure and optimize: land on portal becomes read overview becomes get a key becomes make first successful call becomes integrate. Every step where developers drop off is friction to remove; time to first successful call is the north star metric of a portal. Internal vs external portals differ mostly in trust and polish: internal catalogs optimize for discovery and ownership clarity; external portals optimize for onboarding conversion and legal/rate limit clarity, since your consumers are customers.

Prove it: Take one endpoint's OpenAPI spec and list every downstream artifact it should generate (docs, console, SDK, mock, gateway validation). Then define time to first successful call for a new consumer and name the one onboarding step you'd instrument first.

Level 8, Traffic management & resilience.

Concepts: progressive delivery (canary, blue green, feature flags) at the gateway; load balancing strategies; the resilience quartet (timeouts, retries with backoff+jitter, circuit breakers, bulkheads); backpressure and load shedding; graceful degradation and fallbacks; idempotency as the precondition for safe retries.

Teaching. Two jobs live here: rolling out change safely, and surviving failure gracefully. Both are traffic shaping problems the gateway is positioned to solve.

Progressive delivery means never flipping 100% of traffic to new code at once. Canary routes a small slice (1% becomes 5% becomes 25% becomes 100%) to the new version while watching its error/latency metrics, auto rolling back if they degrade. Blue green keeps two full environments and flips all traffic at once but can flip back instantly if the new one misbehaves. Feature flags decouple deploy from release entirely, code ships dark and is enabled per cohort at runtime.

The resilience quartet protects the caller from a failing dependency, and the four work as a set:

The circuit breaker is the star and it's a small state machine: closed (calls flow, failures counted), open (threshold tripped, calls fail instantly for a cooldown so the sick dependency gets breathing room and callers aren't blocked waiting), half open (after cooldown, let one probe request through, success closes the circuit, failure re opens it).

Backpressure and load shedding are the honest overload responses: when the system is beyond capacity, deliberately shed the lowest value traffic (return to bulk/anonymous callers, protect paying/interactive ones) rather than letting everything degrade into a total collapse. Graceful degradation is the same instinct at the feature level, serve a cached or partial result when the fresh path is down, so users get something instead of an error.

The thread tying this back to design: retries are only safe if the operation is idempotent. Automatically retrying a non idempotent POST can double charge or double create. So the resilience layer and the idempotency key pattern from the design course are the same conversation, you can only turn on aggressive retries once the operations underneath them are safe to repeat.

Prove it: For your dial testing write path (batch writes to Postgres), place a timeout, a retry policy, and a circuit breaker, and explain why each retry must ride on an idempotency key. Then design a canary rollout for a new worm aggregation algorithm: the traffic split, the metric you watch, and the auto rollback trigger.

Glossary.
Control plane / data plane, the management brain (registry, policy, config, changed rarely) vs the hot request path (the proxy, millions of req/s); management platforms are a control plane configuring a fast data plane.
North south / east west, traffic crossing the trust boundary (outside becomes edge, guarded by a gateway) vs service to service inside it (guarded by a service mesh / sidecars).
Request pipeline, the ordered gateway stages: TLS terminate becomes route becomes authenticate becomes authorize becomes rate limit becomes transform becomes proxy becomes transform response becomes log.
Fail open / fail closed, on a dependency failure, allow traffic through (available, unprotected) vs reject it (safe, self inflicted outage); chosen per stage (auth fails closed, quota fails open).
AuthN vs AuthZ, authentication proves who you are; authorization decides what you may do. A valid token is not automatic access.
JWT validation, the four gateway checks: signature, exp, aud, iss. Local verification is fast but non revocable; introspection is a round trip but instantly revocable.
Capability token, an unforgeable grant to one specific action/resource; the token is the authority, sidestepping the confused deputy problem.
mTLS, mutual TLS; both client and server present certificates. Strongest, ops heavy, common for service to service.
Token bucket / leaky bucket / sliding window / fixed window, rate limit algorithms: burst friendly refill / constant drain / trailing window count / naive clock boundary count (which has the boundary burst flaw).
429 + Retry After + RateLimit, the throttle response contract letting a client self throttle instead of guessing.
Version state machine, Preview becomes Active becomes Deprecated becomes Sunset becomes removed; each version walks the same lifecycle.
Translation layer, old version handlers adapting old shaped I/O to one canonical data model, so multiple versions share a single store.
Deprecation / Sunset / Link headers (RFC 8594), machine actionable signals for when an endpoint was deprecated, when it stops responding, and where its successor lives.
Three pillars, metrics (aggregate trends), logs (discrete events), traces (one request across all hops); each blind where the others see.
RED method, Rate, Errors, Duration; the three metrics that summarize any request driven service's health. Track p95/p99, not the mean.
Correlation / trace ID, a per request ID stamped at the gateway and propagated to every log and span, making cross hop debugging a single search.
SLI / SLO / error budget, a measured indicator / its target / the allowed shortfall from 100%, spent deliberately on risk or conserved.
Spec as source of truth, one OpenAPI/AsyncAPI file generating docs, console, SDKs, mocks, and gateway validation, so nothing drifts.
API catalog / registry, the searchable inventory of every API (owner, version, SLO, spec) enabling discovery and impact analysis.
Design first / code first, writing the spec before code (contract is the governance gate) vs generating the spec from code (faster, internal).
Canary / blue green / feature flag, progressive delivery strategies: gradual traffic slice / instant environment flip / runtime per cohort enablement.
Resilience quartet, timeout, retry (with backoff + jitter), circuit breaker, bulkhead; the standard defenses against a failing dependency.
Circuit breaker, a closed becomes open becomes half open state machine that stops calling a dead dependency, fails fast, then probes for recovery.
Backpressure / load shedding, deliberately dropping lowest value traffic under overload to protect high value traffic from total collapse.


Part 5. Api Lifecycle Overview.

API lifecycle overview.
API management is the practice of running an API as a product through its whole life, design, publish, secure, observe, version, deprecate, not shipping it once and walking away.

Intuition.

Think about the difference between building a house and running an apartment building. Design is the blueprint: rooms, plumbing, load bearing walls. Management is the twenty years afterward with tenants inside, leasing units (publishing), locking the front door (securing), watching the utility meters (observing), renovating occupied floors without evicting anyone (versioning), and eventually condemning the old wing on a posted schedule (deprecating). The blueprint is done in a month; running the building never stops.

An API is the same. The endpoint you designed is the blueprint. Everything other people depend on afterward, finding it, trusting it, not getting crushed by it, surviving your changes, is management.

What's actually happening.

The lifecycle has six stages that form a loop, because you re enter design every time you cut a new version.

Design, shape the contract (covered fully in the course). Management picks up at the moment that contract meets real consumers.

Publish, make the API discoverable and self serve: a spec, reference docs, a portal, a key issuance flow. An API nobody can find is functionally unshipped (Level 7).

Secure, every request proves who it is and what it may do before touching a service: authentication, authorization, and the credential mechanisms behind them (Level 3).

Observe, see what the API is actually doing in production: metrics, logs, traces, usage analytics, SLOs. You can't manage what you can't see (Level 6).

Version, evolve the contract without breaking existing clients, running old and new side by side behind a version boundary (Level 5).

Deprecate, retire an old version on a dated, machine actionable runway, confirming via analytics that the last consumer migrated before you pull it (Level 5).

The structural idea underneath all six is the control plane / data plane split.

The data plane is the gateway proxying live traffic, latency critical, touched every request. The control plane is the registry of routes, policies, and specs, updated rarely, by humans or CI. Every commercial platform (Kong, Apigee, AWS API Gateway, Istio) is architecturally a control plane that configures a fast data plane. This split is why you can change a rate limit policy without redeploying the proxy, and why the proxy stays fast by never running management logic inline.

Walkthrough.

Trace one request through the lifecycle stages, which is also a preview of the whole course:
A developer finds your API in the portal (publish), reads the spec, and self serves a key.
Their client sends a request; it hits the gateway (the data plane).
The gateway authenticates the key and authorizes the scope (secure).
It rate limits against the client's plan (secure/protect).
It proxies to the service, then logs and meters the outcome (observe).
Months later you ship v2; the gateway routes and in parallel via the translation layer (version).
Analytics show only two clients still on v1; you set a Sunset date, notify them, and remove v1 once they migrate (deprecate).

Each numbered step is one leaf file in this folder. Read them in order for the arc, or jump to the stage you're weakest on.

Ownership map, "who owns API management" is partly an org design answer, and naming it is a staff level move:

The gateway is the one place those three responsibilities physically meet and are enforced together, which is exactly why it's the center of gravity for the rest of this course.

Tools.
The course (sibling folder), the design half of the lifecycle; this course assumes it. L09 there (the gateway PoC) is the seed L02 here grows from.
Kong / Apigee / AWS API Gateway / Azure APIM, full commercial management platforms; each is a control plane configuring a data plane proxy. Worth naming in an interview even if you've used a hand rolled gateway.
Envoy / Istio, the data plane proxy and service mesh control plane behind most modern east west setups.
OpenAPI / AsyncAPI, the spec formats that anchor publish, and feed docs/SDKs/gateway config (Level 7).
Fastify, the framework your own gateway/services run on; its plugin scoping mirrors how production gateways register policy pipelines at a path prefix.


Part 6. Gateway Architecture.

Gateway architecture.
A gateway is the single reverse proxy door every request walks through, so auth, rate limiting, and logging happen once at the door instead of N times inside N services.

Intuition.

A building lobby has one reception desk. Every visitor signs in (auth), wears a badge (identity), follows the visitor policy (style/validation), and a guard notices anyone making too many trips upstairs (rate limits). The offices upstairs don't each hire a receptionist, they trust the lobby to enforce the baseline and only do their own work. The gateway is that lobby: all traffic enters through one choke point, and services behind it see only pre vetted, pre stamped requests.

What's actually happening.

The gateway is a reverse proxy running an ordered pipeline. The order is a security and efficiency gradient: reject the cheapest to reject, most dangerous requests first, and only spend a backend call on requests that survive every gate.

Why this exact order:
Authenticate before rate limit, per client quotas need a client identity, so you must know who before you can count their requests. Flip these and an anonymous flood eats a real client's quota.
Rate limit before proxy, the whole point is shielding the upstream from load; checking after you've already called it defeats the purpose.
Log last, so the record includes the real status code and latency, not a guess made before the upstream answered.

Traffic taxonomy decides the gateway's shape:

North south traffic (outside clients hitting your edge) is what a classic central gateway guards. East west traffic (service to service inside the boundary) at scale is governed by a service mesh, an Envoy sidecar riding alongside every service instance, applying the same pipeline concepts (auth, retries, tracing) but as distributed sidecars rather than one central door. Same ideas, opposite topology: one lobby vs a guard on every floor.

Fail open vs fail closed is a per stage decision made under dependency failure:

Getting this per stage instead of one blanket policy is the mark of a mature gateway.

Walkthrough.

A concrete Fastify shaped gateway (this is the L09 design course PoC, seen through a management lens):
runs the pipeline: lint/validate authenticate quota check proxy to one of several upstreams, adding and a client identity header on the way out.
Auth failures short circuit to / before any quota work; quota exhaustion returns + before any upstream call.
exposes the enforced policy as data (the control plane registry in miniature) so a caller or CI job can read the rulebook before sending anything.
reports upstream + dependency status and returns when a critical dependency is down, the exact signal a load balancer uses to pull an unhealthy instance out of rotation.
Graceful degradation: if the quota store (Redis) is unreachable, the quota stage fails open (allow) while the auth and lint stages keep failing closed (enforce), availability preserved without dropping the security floor.

Map each of those to a pipeline stage and you've internalized the architecture: routing, authN, authZ, rate limit, transform, proxy, observe, in that order, every request.

Tools.
Fastify, the HTTP/routing layer; its plugin scoping lets you register the whole gateway as a sub application at a path prefix, mirroring production gateway structure.
Envoy, the industry standard data plane proxy; the pipeline concepts here are literally its filter chain.
Istio / Linkerd, service mesh control planes for the east west sidecar topology.
Kong / AWS API Gateway / Apigee, managed north south gateways; know that each is a control plane configuring a proxy.
NGINX / HAProxy, the classic reverse proxies many gateways are built on or around.
Chrome DevTools Network, inspect the headers the gateway adds/strips (, correlation ID) on real traffic.


Part 7. Authn Authz At The Edge.

AuthN & AuthZ at the edge.
Authentication proves who is calling; authorization decides what they may do. A valid token is identity, not permission, and conflating the two is the classic edge security bug.

Intuition.

A badge at a building proves you're you (authentication). It does not, by itself, open the server room, that door checks whether your badge is on the server room access list (authorization). Everyone confuses these until they've shipped the bug where a logged in user could read someone else's data because the code checked "are you authenticated?" and forgot "are you authorized for this record?"

What's actually happening.

Two distinct questions, answered in order at the gateway:

Note the status codes carry the distinction: 401 means "I don't know who you are" (authentication failed); 403 means "I know who you are and you're not allowed" (authorization failed). Returning the wrong one leaks information or confuses clients.

Credential mechanisms, weakest to strongest:

JWT validation at the gateway is four checks, not one, and every one stops a specific attack:

The aud (audience) check is the one people skip and regret: without it, a token legitimately issued for one service is happily accepted by another, so a leak anywhere becomes a leak everywhere.

The validation strategy is a real tradeoff:

Capability tokens are worth their own beat because they invert the model. Instead of "here's who I am, now go check a permissions table," the capability token carries the permission: an unforgeable grant to one action on one resource, with no authority beyond it.

This sidesteps the confused deputy problem, where a privileged middleman is tricked into misusing its authority for a caller, because the token holds only the narrow authority the caller was actually granted. Even a fully compromised client can't reach room 43, because it never held authority for it. This is exactly the model behind per room live session access and sandboxed iframe designs: hand out the smallest possible grant.

Authorization at the edge is usually scope checking kept coarse: the JWT carries, and the gateway rejects a write route if the write scope is absent. Fine grained, row level checks ("is this your session?") stay in the service that owns the data, the gateway does the cheap coarse gate, the service does the expensive specific one.

Walkthrough.

Securing a live dial testing session end to end:
A moderator authenticates once and receives a JWT with.
Creating session S mints capability tokens, one per participant, each scoped to room S only.
A participant connects to the SSE results stream presenting their capability token.
The gateway validates it: signature (unforged), exp (fresh), aud (this streaming API), and that the capability names room S.
A leaked token from room S is worthless against room T, it grants no authority there. Contrast a naive broad JWT with, where the same leak exposes every session. That contrast, narrow capability vs broad scope, is the whole argument for capability tokens in one picture.

Tools.
jsonwebtoken / jose, JWT signing and verification libraries; jose is the modern choice for the four check validation at the edge.
OAuth2 / OIDC providers (Auth0, Okta, Cognito, Keycloak), issue the tokens the gateway verifies; the issuer's JWKS endpoint publishes the public keys for local verification.
Capability token pattern, hand rolled: a signed, opaque grant to one resource; the model behind sandboxed iframe and per room access designs.
mTLS via the reverse proxy / service mesh, Envoy or NGINX handles cert based mutual auth for east west traffic.
Zod, validate the decoded token's claim shape before trusting any field.
curl H "Authorization: Bearer.", probe each check in isolation: send an expired token, a wrong aud token, a missing scope token, and confirm the exact 401/403 each produces.


Part 8. Rate Limiting Quotas.

Rate limiting & quotas.
Rate limiting protects the system in the short term (no more than 10 req/s); quotas govern the long term (100k req/month). Same machinery, different time horizon and purpose.

Intuition.

A highway on ramp meter lets one car per green light onto the freeway, that's rate limiting, smoothing a burst so the road never seizes. Your monthly data cap is a quota, a long horizon accounting of total usage for fairness and billing. Both cap consumption, but one is about instantaneous flow and the other about cumulative volume, and you usually want both.

What's actually happening.

The distinction drives everything downstream:

Four canonical algorithms, each fixing the previous one's flaw:

The picking rule:
Token bucket, you want to allow controlled bursts (an idle client spending saved capacity is fine).
Sliding window, you want strict trailing fairness with no boundary loophole.
Leaky bucket, you need a constant downstream rate to protect a fragile dependency.
Fixed window, the naive baseline you upgrade away from.

Distributed rate limiting is the non obvious scaling trap:

The standard Redis sliding window implementation is a sorted set per client: score = Unix timestamp, member = a per request nonce. ZREMRANGEBYSCORE prunes entries older than the window, ZADD inserts the new request, ZCARD counts what remains, all three pipelined into one round trip, so the whole check costs a single network hop shared across every instance.

The response contract is as important as the algorithm:

Those headers let a well behaved client self throttle before getting rejected. An API that drops requests without them forces every client to guess and retry blindly, which makes overload worse.

Tiering is where this meets the business: the same sliding window machinery, keyed by the client's plan looked up from the control plane registry, free (10 req/s, 100k/mo), pro (100 req/s, 10M/mo), enterprise (custom).

Walkthrough.

A gateway quota check, end to end:
Request arrives with (already authenticated, identity must precede counting).
The gateway looks up the client's plan from the registry to get its limit.
It runs the pipelined Redis sorted set check against: prune, add, count.
Count proxy the request, return decremented.
Count limit +, no upstream call made.
A "flood x12" burst against a 10/s limit: the first 10 succeed, the rest get, and the sorted set visibly drains and refills ( in ).
If Redis is unreachable, the quota stage fails open (allow) while auth keeps failing closed, availability without dropping the security floor.

Tools.
ioredis / redis, the client for the sorted set sliding window; pipeline batches the three ZSET commands into one RTT.
Redis sorted sets, the data structure: ZADD inserts a timestamped entry, ZREMRANGEBYSCORE evicts stale ones, ZCARD counts.
@fastify/rate limit, a ready made plugin if you don't hand roll; know what it's doing underneath.
Envoy / Kong rate limit filters, how commercial gateways implement the same algorithms in the data plane.
redis cli, inspect live window state.
The draft headers, the emerging standard response contract; emit them so clients can self throttle.


Part 9. Versioning Deprecation.

Versioning & deprecation.
You cannot un ship a contract. Once a client reads a field, its shape is a promise, so evolution means running old and new side by side behind a version boundary and retiring the old on a dated runway.

Intuition.

A coffee shop renames "small / medium / large" to "8oz / 12oz / 16oz." It can't force every regular to relearn the menu overnight, so for a while it honors both, "give me a small" still works while the new names take hold. Eventually it posts a sign: "as of March 1, we'll only use ounces." That's the entire versioning and deprecation discipline: keep the old promise alive during a transition, then end it on a posted, dated schedule so nobody is surprised.

What's actually happening.

Every version walks the same state machine, and management is largely about moving versions through it deliberately:

Three ways to express the version boundary, each a real tradeoff, viewed through the management lens of "how easily can the gateway route on it":

From a management standpoint URL prefix usually wins because the gateway routes on path without parsing anything.

Underneath any boundary is the translation layer, the thing that stops "we versioned" from rotting into "we run two databases":

The discipline that makes this survivable is knowing breaking vs non breaking cold:

A contract test in CI diffs the proposed schema against the published one and blocks the deploy if any breaking rule matches, the automated gate that lets an API evolve for years without breaking a client that worked last year.

Deprecation becomes machine actionable through three headers on every deprecated version response:

These turn "we'll remove this someday" into a dated runway a client's own tooling can act on, instead of a note in a changelog nobody reads.

The final management piece is consumer migration tracking: the gateway's analytics (Level 6) tell you exactly who is still calling v1. That converts the scary question "is it safe to remove v1?" into a concrete one, "these three integrations still call it; email them", so you retire on evidence, not hope.

Walkthrough.

A full v1 sunset, start to finish:
Ship v2 alongside v1; both route through the gateway, both hit the shared store via the translation layer.
Deprecate v1: every v1 response now carries Deprecation, Sunset (say, 6 months out), and Link to v2.
Announce: changelog, email to known consumers, portal banner. The runway length matches your consumers' release cadence, longer for mobile apps and third parties you don't control.
Track: gateway analytics show v1 call volume by client, trending toward zero.
Confirm: two weeks before Sunset, only one client remains on v1; reach out by name.
Remove: on the Sunset date, v1 returns with a pointer to v2, then is retired. No surprises, because the date was posted and enforced from the moment of deprecation.

Tools.
URL prefix routing at the gateway, the simplest boundary to operate; route and to the right handler set.
The translation layer pattern, adapters mapping each version's shape to one canonical model; hand rolled, the heart of multi version support.
Contract testing (from L08 / folder), the CI gate diffing proposed vs published schema against the breaking rule table.
RFC 8594 (Deprecation / Sunset headers), the standard for machine actionable retirement signals.
Gateway analytics, the migration tracking source of truth for who's still on the old version.
OpenAPI diff tools (oasdiff), automatically classify a spec change as breaking or non breaking in CI.


Part 10. Observability Analytics.

Observability & analytics.
You cannot manage what you cannot see. Metrics tell you something is wrong, traces tell you where, logs tell you exactly what, and you need all three.

Intuition.

A car dashboard is metrics: the temperature gauge spikes and you know something is overheating, but not what. Popping the hood and following the coolant line is a trace: you walk the system hop by hop until you find the hot spot. The mechanic's diagnostic printout is logs: the precise event, "thermostat stuck closed at 14:32." Each view is useless for the others' job. The gauge can't tell you which part; the printout can't show you a trend. Observability is running all three at once.

What's actually happening.

The three pillars, and the exact question each answers:

The debugging loop uses them in sequence:

For a request driven API the metric shortlist is the RED method:

The glue that makes cross hop debugging possible is a correlation ID (trace ID):

Distributed tracing (OpenTelemetry is the standard) formalizes this: each hop emits a span sharing the trace ID, and the spans assemble into a waterfall showing which hop ate the latency.

The management layer adds a distinction pure operators miss:

Finally, SLIs / SLOs / error budgets turn all this into a management contract:

Walkthrough.

Debugging "the dial results feel laggy" on your SSE stream:
Metric: alert on the results stream RED, specifically p99 event delivery latency crossing, say, 500ms. The alert tells you something is slow.
Trace: pull a slow request by its correlation ID; the span waterfall shows the delay is in the Postgres batch write hop, not the SSE fan out.
Log: the log line for that span shows the batch grew huge under load, so the write blocked. Root cause found, three views, one path.
SLO: define one for the path, "99% of dial updates delivered to subscribers within 300ms over 30 days." While the error budget holds, you can ship the new worm aggregation algorithm; if a bad deploy burns the budget, you freeze and stabilize.
Analytics: separately, per session usage counts feed capacity planning (how many concurrent rooms can one node hold) and, later, deprecation tracking when you version the results contract.

Tools.
OpenTelemetry, the vendor neutral standard for traces, metrics, and logs; instrument the gateway and services once, export anywhere.
Prometheus + Grafana, metrics collection and dashboards; the RED panels live here.
Jaeger / Tempo / Honeycomb, trace storage and the span waterfall view.
Structured logging (pino), JSON logs with the correlation ID as a field, so search is exact instead of regex over text. Pairs naturally with Fastify.
Sentry, error aggregation and alerting on the Errors pillar.
The gateway's own access log, the single richest analytics source, since every request already passes through it: consumer, endpoint, status, latency, quota state.


Part 11. Developer Portal Catalog.

Developer portal & catalog.
An API nobody can find or figure out is functionally unshipped. The portal is your API's product surface, and the thing that keeps it truthful is generating it all from one spec.

Intuition.

Imagine a library with no catalog and no signs. The books exist, but finding one means asking a librarian who may or may not remember where it is, and if the shelves get rearranged, every remembered location is now wrong. A developer portal is the catalog and the signage: it lets people find the API, understand it, and try it without asking a human. The catch that ruins most portals is drift, the signage says shelf 3 but the book moved to shelf 7. The fix is to generate every sign from one authoritative map.

What's actually happening.

The load bearing idea is the spec as single source of truth. One OpenAPI (for REST) or AsyncAPI (for event/streaming) file describes every path, parameter, and response shape, and everything else regenerates from it:

The payoff is no drift: the single most trust destroying API defect is docs that say one thing while the API does another, and generating docs from the same spec the gateway validates against makes that defect structurally impossible.

This forces a workflow choice:

Governance heavy orgs lean design first because reviewing the spec is where breaking changes get caught before code exists.

The portal and the catalog are twins with different jobs:

Onboarding is a funnel you can measure and optimize:

Internal vs external portals differ mostly in what they optimize: internal catalogs optimize for discovery and clear ownership (so forty teams don't build forty user services); external portals optimize for onboarding conversion and legal/rate limit clarity, because there the consumers are customers.

Walkthrough.

Standing up the publish stage for one endpoint:
Write (or generate) its OpenAPI spec, the contract.
From that one file, generate: reference docs, an interactive try it console, a typed client SDK, a mock server for consumers to build against before you're done, and the gateway's request validation config.
Add a CI lint that diffs any spec change against the published version (the L05 breaking change gate).
Register the API in the catalog with owner, version state, and SLO, so it's discoverable and its blast radius is knowable.
Instrument the onboarding funnel; watch time to first successful call and remove the highest friction step first (usually key issuance or a confusing first example).

Tools.
OpenAPI (REST) / AsyncAPI (events, SSE, WebSockets), the spec formats; AsyncAPI is the right one for your dial testing streaming surface.
Swagger UI / Redoc / Scalar, render the spec into browsable docs + a try it console.
openapi typescript / openapi generator, generate typed clients and server stubs from the spec.
Prism / Microcks, spin up a mock server from the spec so consumers integrate before the real API is finished.
Backstage, Spotify's open source developer portal + service catalog; the reference implementation of the catalog half.
Spectral, lint OpenAPI specs in CI against org style rules and breaking change checks.


Part 12. Traffic Management Resilience.

Traffic management & resilience.
Two jobs the gateway is positioned to do: roll out change safely (canary, blue green), and survive failure gracefully (timeouts, retries, circuit breakers). Both are traffic shaping problems.

Intuition.

When a restaurant tries a new dish, it doesn't reprint every menu overnight, it offers the dish to a few tables, watches whether plates come back clean, and only then rolls it out. That's a canary. And when a supplier fails to deliver, a good kitchen doesn't let the whole service collapse, it 86s that one dish, keeps everything else flowing, and checks back later to see if the supplier recovered. That's a circuit breaker. Traffic management is running your API with both instincts: cautious rollout, graceful failure.

What's actually happening.

Progressive delivery, never flip 100% of traffic to new code at once:

The resilience quartet protects a caller from a failing dependency; the four work as a set:

The circuit breaker is the centerpiece and it's a small state machine:

Backpressure and load shedding are the honest responses to genuine overload:

Graceful degradation is the same instinct at the feature level: when the fresh path is down, serve a cached or partial result so users get something rather than an error page.

The thread back to design, retries are only safe if the operation is idempotent:

Walkthrough.

Hardening the dial testing write path and rolling out a new algorithm:
Timeout on the Postgres batch write, if a write hangs, fail it fast rather than letting it block the accumulator flush and back up every room.
Retry with backoff + jitter on transient DB errors, but only because each batch write rides an idempotency key, so a retried batch never double writes the same dial samples.
Circuit breaker around Postgres, if it's down, trip open, stop hammering it, and (graceful degradation) keep the in memory LiveRoom accumulators serving the live worm from memory while writes are paused, flushing once the breaker half opens and recovers.
Canary for a new worm aggregation algorithm: route 5% of rooms to the new two level mean variant, watch the aggregated curve error metric and p99 latency against the stable path, ramp to 100% only if both hold, auto rollback the instant the error metric diverges.
Load shedding under a traffic spike: if the node is saturated, shed new anonymous viewer connections with before dropping any active moderator or participant stream.

Tools.
Envoy / Istio, canary and traffic splitting at the data plane; weight based routing between versions.
Argo Rollouts / Flagger, automate the canary ramp + metric driven auto rollback.
opossum (Node circuit breaker), the closed/open/half open state machine as a library around any async call.
cockatiel / p retry, retry with backoff and jitter and timeout policies for Node.
Feature flag platforms (LaunchDarkly, Unleash), decouple deploy from release for per cohort enablement.
The idempotency key pattern ( L04), the precondition that makes any of the retry tooling safe on write paths.


Part 13. Debug.

API Management: Debugging at Staff Level.
This layer fails at the seams, the door, the counter, the version boundary, the retry loop, where cross cutting policy meets live traffic. The staff skill is reading the flow in the right order, cutting the search space in half at each step, and knowing the exact moment to stop root causing and stabilize instead.

The management layer is not where business logic lives, so its bugs have a distinct flavor: they're rarely "the code computed the wrong number." They're "the door admitted something it shouldn't," "the counter drifted," "the contract changed under a consumer," "the retry storm took down the thing it was trying to protect." These are topology and flow bugs, and they hide in the gaps between components that each look healthy in isolation.

How this layer fails.

A taxonomy specific to running APIs as a governed product, not generic "the server is down":
Pipeline order faults. The gateway stages run in the wrong order or a stage is mis placed. Rate limit before auth lets an anonymous flood consume a real client's quota; authorize before authenticate leaks information about what exists; log before the upstream answers records a guessed status. The pipeline is a security and efficiency gradient, and getting the order wrong is a behavior bug that no single stage's unit test catches.
Fail posture faults. A stage fails open where it should fail closed (a dependency blip silently drops the security floor) or fails closed where it should fail open (Redis blips and takes the whole API down over a non critical quota check). The system is "up" and "down" in ways that don't match any component being broken.
Distributed counter drift. Per instance rate limit counters behind a load balancer, or a keying mismatch, so a client gets N no its quota or gets throttled early. Nothing errors; the limit is just quietly wrong.
Silent contract breaks. A schema compatible but meaning incompatible change ships, a field that now means something subtly different, or is populated less reliably. Consumers break in production while every test stays green.
Version boundary bleed. The translation layer leaks: a v2 change accidentally alters v1 behavior because they share a store and the adaptation isn't clean, breaking clients you thought were frozen.
Deprecation runway failures. A version is sunset while a consumer you didn't know about was still calling it, because migration tracking was never wired up, the outage arrives on the sunset date and surprises you.
Resilience mechanism backfire. Retries without backoff+jitter create a thundering herd that amplifies the original blip into an outage; a circuit breaker that's too sensitive opens under normal variance and manufactures the downtime it was meant to prevent; a missing timeout lets one slow upstream hang every caller.
Cardinality and cost blowups. A correlation ID or a per consumer label accidentally added as a high cardinality metric dimension melts the metrics store, an observability tool becomes the incident.

The triage sequence.

The order of your first fifteen minutes is itself a technique. Do it in this sequence and each step narrows the next; do it out of order and you drown.
Scope and timing, from metrics, first, always. Is something wrong, how much, and since when? Read RED, Rate, Errors, Duration at p95/p99. The single most valuable fact is the start time, because you immediately ask: does it line up with a deploy, a config push, a traffic surge, or a dependency's own incident? Timing correlates the symptom to a cause faster than any log. You look here first because it's the cheapest lens and it tells you where to point the expensive ones.
Shape of the blast radius, one endpoint or all? one consumer or everyone? one region/instance or global? This is the highest information question in the whole sequence because it eliminates whole classes of cause at once. All endpoints becomes shared infrastructure (gateway, auth, the store). One endpoint becomes that route or its upstream. One consumer while the blend looks fine becomes stop trusting the dashboard and switch to per consumer analytics; aggregates are hiding it. One instance becomes that node, not the system.
Trace one representative failing request. Now that you know roughly where, pull a trace and let the waterfall show you which hop ate the latency or returned the error. You do this third, not first, because without steps 1, 2 you don't know which request is representative, and a trace of the wrong request sends you down a false trail.
Read the failing hop's logs by correlation ID. Only now, with the exact hop identified, do you spend attention on discrete detail, the precise validation reason, the auth rejection, the upstream's error body. This is last because it's the most expensive to search and the easiest to get lost in.

The through line: cheap and aggregate before expensive and specific. Metric tells you that and roughly where; trace tells you which hop; log tells you why. Each step hands the next a smaller haystack.

Localizing the fault.

The domain specific bisection question is always: what's the cheapest cut that halves the search space?
Bisect the pipeline. The gateway pipeline is an ordered chain, which makes it a natural binary search. Reproduce the request and ask which gate it died at, a says it never got past authenticate, a says it reached rate limit and no further, a says it made it all the way to proxy and the upstream is the problem. The status code alone tells you which half of the pipeline to stop looking in. This is why reading the exact status before anything else is such high leverage.
Bisect the boundary: door or downstream? Compare what the gateway received against what the upstream returned. If a manual probe (curl) straight past the gateway to the service reproduces the failure, the gateway is exonerated and you've halved the system. If it doesn't reproduce, the fault is in the gateway's transform/policy layer. One probe cuts the topology in two.
Bisect by consumer key. When only some traffic fails, split by client/plan/scope. If it's exactly the free tier, suspect tiering config; if it's exactly one integration, suspect their request shape or a scope they lack; if it's exactly the callers hitting a new version, suspect the boundary. The dimension that cleanly separates broken from healthy is the cause's fingerprint.
Bisect by time against the change log. If step 1 timing points at a moment, bisect deploys and config pushes around it. Gateway config drift, where the effective running policy diverges from the committed source, is a whole genre of "we didn't change anything" incidents; diffing effective vs intended config is the cut that finds it.
Bisect the fan out. For a distributed symptom, the question is one node or all. Pull one instance from rotation and watch: if the symptom follows the node, it's local (a bad instance, a stale config, a saturated bulkhead); if it stays, it's shared (the store, the auth issuer, an upstream).

The hard bugs.

The classic nightmares of this domain, and how a staff engineer corners each:
The distributed rate limit heisenbug. A client intermittently exceeds its limit, but only sometimes, and never when you watch. Cause: per instance counters behind a load balancer, the client's excess depends on how the balancer happened to spread their requests across instances, so it's load dependent and won't reproduce under a clean single instance test. Corner it by inspecting the shared store's actual key under live multi instance traffic, not by re testing against one instance. If the store shows a lower count than the client actually achieved, your instances aren't sharing state, that's the whole bug.
The retry storm / thundering herd. A minor upstream blip becomes a full outage minutes later. Cause: every client retries the transient failure in lockstep, and without exponential backoff and jitter the synchronized retries hammer the recovering upstream flat, then its failure triggers more retries, a self amplifying stampede. Corner it by looking at the shape of the traffic curve, not its height: a stampede shows synchronized spikes at retry intervals. The fix is jitter (desynchronize the herd) plus a circuit breaker (stop calling the dead dependency at all during cooldown). Retries are only ever safe on idempotent operations, a retried non idempotent POST doesn't just storm, it double charges.
The prod only contract break. All tests green, one consumer down in production. Cause: a schema compatible, meaning incompatible change, the field's shape is unchanged so the contract test blessed it, but its semantics or population rate shifted, and one consumer depended on the old meaning. Corner it by diffing not the schema but the actual response values against a captured baseline of real traffic, and by checking which consumer broke and what they read, the contract test can't see meaning, so you have to.
The clock driven quota cliff. Quotas reset or throttle wrong at boundaries. Cause: fixed window counters resetting on a clock boundary (the boundary burst flaw, 100 requests in the last second of one window plus 100 in the first second of the next is 200 in two seconds), or /Sunset math done in the wrong timezone or against a skewed node clock. Corner it by lining the anomaly up against wall clock boundaries: if the spikes land exactly on the minute, it's the window resetting, and the fix is a sliding window that has no boundary to game.
The masked outage circuit breaker. Everything reports healthy, but a chunk of functionality silently returns fallbacks. Cause: a circuit breaker opened (correctly protecting callers from a dead dependency) but the open state itself isn't alerted on, so the dependency's outage is hidden behind graceful degradation, you're serving stale/partial results and nobody's paging. Corner it by treating breaker open as a first class alerting signal, and by watching for the tell: error rate suspiciously flat and low on a path that should be noisy, because fast failing at the breaker looks like success to a naive success metric.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
A wall of / at the gateway looks like a gateway bug. It almost never is, the gateway is faithfully reporting that the upstream failed. The gateway is the messenger; the fault is one hop deeper. Blaming the door for what the room did behind it wastes the first ten minutes of most incidents.
A healthy aggregate dashboard "proves" everything's fine while one enterprise consumer gets 100% errors. The blend averages the catastrophe into invisibility. A green dashboard is evidence of nothing when the complaint is specific to one consumer, switch lenses to per consumer analytics before you tell the customer it's on their end.
Latency "caused by the database" because the DB span is longest in the trace. Sometimes the DB is slow because it's being hammered by a retry storm originating in the resilience layer, the DB is the victim, not the cause, and "optimize the query" treats the symptom while the herd keeps stampeding.
A rate limiter that's "broken" because legitimate traffic gets 429s. A perfectly functioning limiter set to the wrong threshold is indistinguishable from a broken one from the outside. Don't debug the algorithm; check whether the number is wrong first, it usually is.
"The deploy is fine, error rate didn't move" right after a canary. If the canary is 5% of traffic, a total failure of the new version only moves the blended error rate by 5%, easily inside normal noise. You have to look at the canary's own metrics in isolation, not the blend, or a broken release passes its own health check.
Auth failures blamed on "the token being wrong" when the real cause is an aud or iss mismatch, the token is valid, just minted for a different audience or issuer. The generic "401" hides which of the four JWT checks (signature, exp, aud, iss) actually failed; read which check rejected it before you go tell the client their credentials are bad.

When to stop debugging.

Staff level judgment is knowing that root cause is not always the first job, stopping the bleeding is. The discipline is mitigate first when the blast radius is growing or customers are down, and root cause afterward from the evidence you preserved.

Stabilize first when: the error budget is burning fast, the impact is spreading (a retry storm amplifying, a canary degrading), or you have a known safe previous state. The fastest safe levers, roughly in order:
Roll back the change if timing points at a recent deploy or config push. A rollback to a known good state is almost always faster and safer than diagnosing forward under pressure, you can find the root cause at leisure once traffic is healthy. This is why versioned, diffable gateway config earns its keep: it makes rollback a first class move.
Flip the canary back to 100% stable, that's the entire point of progressive delivery; auto rollback should already be armed on the metric you watch.
Shed the lowest value load, return to bulk/anonymous callers to protect paying, interactive traffic, rather than letting everything degrade into total collapse.
Open the circuit / shorten the timeout on a flapping dependency so it stops hanging every caller, accepting graceful degradation as the temporary price.

Preserve evidence while you stabilize, mitigation must not destroy the crime scene:
Before rolling back, capture the state that proves the cause: a trace of a failing request, the correlation IDs, a snapshot of the effective gateway config, the rate limit store's key state, sample failing responses. A rollback that erases the only evidence turns one incident into two.
Record the exact timeline, when it started, when you mitigated, what you changed, because the post incident root cause depends on correlating symptom to change, and memory is unreliable an hour later.
Leave the failing version reachable in a non serving way if you can (a held instance, captured requests), so you can reproduce against it after traffic is safe.

The mental model: an outage is a fire, not a puzzle. You put the fire out first and solve the puzzle from the ashes. The engineer who insists on root causing live, while the error budget drains, has confused their curiosity with the company's priority. Mitigate, preserve, then investigate.

See also.
Tools, the instrument panel these techniques drive
API Management, the full course, the eight level lifecycle map and glossary (this folder's overview and concept index)
L06, Observability & analytics L08, Traffic management & resilience
incident response, the broader mitigate first / evidence preservation discipline
resilience failure handling, retries, circuit breakers, and backpressure in depth
slos and alerting, error budgets as the signal for when to stop shipping and stabilize


Part 14. Tools.

API Management: Tools.
The staff engineer's instrument panel for running a fleet of APIs as a governed product, the gateway console, the observability stack, the rate limit store, and the spec that feeds them all, and, more importantly, knowing which one to reach for when the pager goes off.

API management is fundamentally about topology and flow: where requests enter, what they pass through, who owns each config, and how state moves over time. Your tools are the lenses that make that flow visible and controllable. The tutorial teaches you to open each one; this teaches you what question each one actually answers, the one move that earns its keep, and, most important, the blind spot that will burn you if you trust it past where it can see.

The toolbox at a glance.

Core tools, deeply.

The gateway admin / config plane.

What it is. The control plane for your ingress, the registry of routes, the policy definitions (auth, rate limit, transforms), and the health of the data plane proxy that enforces them. This is where the request pipeline from Gateway architecture is declared: TLS terminate becomes route becomes authenticate becomes authorize becomes rate limit becomes transform becomes proxy becomes transform response becomes log.

How a staff engineer actually uses it. Not to click policies on and off, to answer "what is really enforced, in what order, right now?" The dangerous gap in every gateway is between the config you think is live and the config actually running the hot path. So the staff move is to read the effective config as data, not to trust the UI's summary. In the L02 PoC this is the endpoint: the enforced policy exposed as data so a human or a CI job can diff intended against actual. When a reject is mysterious, you go straight to the ordered pipeline and ask which gate fired first, because order is behavior. Rate limiting declared before auth is not a cosmetic mistake; it lets an anonymous flood eat a real client's quota.

Power move. Treat the gateway config as version controlled artifact and diff the effective running policy against the committed source on every deploy. Drift between them is the root cause of a whole genre of "but we didn't change anything" incidents.

Blind spot. The gateway sees every request cross the door but knows almost nothing about why the upstream failed. It reports the status the service returned; it cannot tell you the service's internal cause. A wall of 502s at the gateway is a symptom whose cause lives one hop deeper, the gateway will happily point you at itself when the fault is entirely downstream.

The observability stack, the three pillars, used as a sequence.

What it is. Metrics (aggregate trends), logs (discrete events), traces (one request across all hops), each blind exactly where the others see, per Observability & analytics.

How a staff engineer actually uses it. Not as three separate dashboards you stare at hopefully, but as an ordered pipeline: an alert fires (metric) becomes you open the trace becomes the trace points at the slow or failing hop becomes you read that hop's log line becomes root cause. The amateur pattern is to jump straight into log grep and drown. The staff pattern is to let the cheap aggregate tell you that something is wrong and roughly where, let the trace tell you which hop, and only then spend attention on the expensive discrete detail. On the metrics themselves, you read the RED trio, Rate, Errors, Duration, and you read Duration as p95/p99, never the mean, because the mean launders the tail where your worst served users actually live.

Power move. Alert on the symptom the user feels (p99 latency, error rate on the critical path against its SLO), not on causes (CPU, memory). Cause based alerts page you for things that don't matter and stay quiet for things that do; symptom based alerts tied to an error budget page you exactly when a human should care.

Blind spot. Metrics are aggregates, they will tell you 2% of requests are failing and cheerfully hide which 2%. If one enterprise customer is getting 100% errors while everyone else is fine, the blended error rate barely twitches. Aggregates conceal per consumer catastrophes; that's why analytics keyed by consumer (below) exists as a separate lens.

The correlation ID and structured logs.

What it is. The unique ID the gateway stamps on every incoming request and propagates downstream in a header, so every log line and every trace span for that request carries the same ID. Logs are the discrete, timestamped record of what happened in one event.

How a staff engineer actually uses it. As the join key that turns "grep and pray across five services" into a single search. When a customer says "my 3:47pm request failed," you don't hunt, you get the correlation ID (from their response headers, your access log, or the trace) and pull every record across every hop with one query. The whole value of structured (not free text) logs is that they're queryable by field: filter to client id, route, status, and the reason field jumps out. Free text logs force a regex archaeology dig; structured logs answer questions.

Power move. Return the correlation ID to the client in a response header. Then a customer's bug report arrives with the exact ID attached, and your triage time collapses from "reproduce it" to "look it up."

Blind spot. Logs are only as good as what you thought to log before the incident, and they're expensive at volume so you can't log everything. The failure you're chasing is disproportionately the one nobody instrumented, and you cannot retroactively add a log line to a request that already happened. Logs answer questions you anticipated, not the one you didn't.

The rate limit store (Redis).

What it is. The shared counter behind distributed rate limiting, canonically a Redis sorted set per client key (score = timestamp, member = nonce), pruned and counted in one pipelined round trip. See Rate limiting & quotas.

How a staff engineer actually uses it. As the source of truth when 429s don't add up. The classic bug is a per instance in memory counter behind a load balancer: five gateway instances each allow the full limit, so a client silently gets 5 no its quota, or, inversely, a key derivation mismatch splits one client across keys and throttles them early. When the numbers are wrong, you inspect the actual key the store is counting under and confirm every instance is reading and writing the same shared key. You also decide its failure posture deliberately: this stage fails open (serve briefly unmetered) rather than take the whole API down because Redis blipped, while auth next door fails closed.

Power move. Make the throttle response legible: + + the // headers, so a well behaved client self throttles before you have to reject it. An API that drops requests without these headers forces every client to guess and turns a fair use limit into a support ticket.

Blind spot. The store tells you the count; it cannot tell you whether the limit is right. A perfectly functioning rate limiter set to the wrong threshold looks identical to a broken one from the outside, legitimate traffic getting 429s. The store confirms enforcement is working; only analytics and the business context tell you the number was wrong.

The spec, the linter, and the contract test.

What it is. The OpenAPI/AsyncAPI file as the single source of truth, plus the CI gate that diffs a proposed schema against the published one. From Developer portal & catalog and Versioning & deprecation.

How a staff engineer actually uses it. As the governance gate, not documentation. The spec is what generates the docs, the try it console, the SDKs, the mock server, and the gateway's request validation config, so the whole class of "docs say one thing, API does another" drift is designed out. The contract test is where you make the breaking vs non breaking call mechanical: removing a field, renaming one, narrowing a type, adding a required request field, or tightening validation all break consumers; adding an optional field, a new endpoint, or widening a type are safe. The test encodes those rules and blocks the deploy when a breaking change appears.

Power move. Design first for anything public or partner facing: write and review the spec before the code, because the contract review is the governance conversation, and it's a hundred times cheaper to move a field in YAML than after three integrators shipped against it.

Blind spot. The spec describes the shape of the contract, not its semantics. It cannot tell you that now means something subtly different than it did last quarter, or that a field is populated less reliably than before. Schema compatible, meaning incompatible changes sail straight through a contract test, the nastiest deprecation bugs are the ones the linter blesses.

Choosing under pressure.

The wrong first tool costs you the first ten minutes of an incident. Match the tool to the situation:
"Error rate just spiked." Metrics first (confirm scope and start time and whether it tracks a deploy), then a trace of a failing request to find the hop, then that hop's logs for the cause. Do not open logs first, you'll drown in volume before you know where to look.
"This one customer says it's broken, but the dashboard looks fine." Skip aggregate metrics, they're averaging the problem away. Go to API analytics filtered to that consumer, or grab their correlation ID and pull the trace + logs directly. Per consumer catastrophes hide inside healthy blended numbers.
"429s are firing when they shouldn't." The rate limit store first, inspect the actual key and count, and confirm all gateway instances share it, before you touch the algorithm or the limit. Most surprise 429 bugs are keying or per instance counter bugs, not the threshold.
"We're about to ship a schema change." The contract test / schema diff first, in CI, before merge, not after deploy when a consumer's already broken. If it's a breaking change, the tool's job is to stop you and route you to a new version boundary.
"A downstream dependency is flapping." Metrics to confirm the blast radius, then the gateway/mesh circuit breaker state, is it open, and is it protecting callers or masking the outage? See Traffic management & resilience.

Setup that pays rent.

The staff move is that the incident is not the time to add logging. Everything below is configured before you need it, because each one is worthless if it's introduced after the fire starts:
Correlation IDs, stamped at the gateway and propagated everywhere, from day one. Retrofitting a trace ID across ten services mid incident is impossible; the requests you most need to trace already happened without one. This is the single highest leverage thing to instrument early.
RED metrics on every route, with alerts tied to SLOs, not to raw thresholds. Define the SLI (fraction of requests under your latency target), the SLO (the number over a window), and the error budget before launch, so "is this bad enough to page someone" is a settled question, not a 3am judgment call.
The and endpoints (or their equivalents): enforced policy exposed as data so you can diff intended vs actual, and a health signal that returns when a critical dependency is down, the exact signal a load balancer uses to pull an unhealthy instance from rotation.
The contract test wired into CI as a blocking gate. A schema diff that only warns is theater; it has to be able to fail the build, or the first breaking change ships the day everyone's in a hurry.
API analytics keyed by consumer, always on. You cannot reconstruct "who was calling v1 before we removed it" after the fact. Migration tracking, capacity planning, and abuse detection all depend on usage data you were already collecting, the gateway is the one place every request passes through, so it's the one place that can produce it for free if you turn it on early.
The rate limit response headers  and a deliberate fail open/fail closed posture per stage, decided and documented up front, because "what happens when Redis is down" is a question you want answered by design, not discovered in production.

See also.
Debugging at Staff Level, the playbook for when these instruments show something wrong
API Management, the full course, the eight level lifecycle map and glossary (this folder's overview and concept index)
L02, Gateway architecture L04, Rate limiting & quotas L06, Observability & analytics
slos and alerting, going deeper on SLIs, SLOs, and error budgets
opentelemetry, the tracing standard behind the correlation ID workflow
resilience failure handling, the resilience quartet in depth


Part 15. Dictionary.

API Design & Management, Dictionary.

Every term this guide uses, defined plainly, grouped by the rung it belongs to. Alphabetical within each group.

Lifecycle & the two planes.

API management, running an API as a product through its whole life (design, publish, secure, observe, version, deprecate), not shipping it once and walking away. becomes L01

Control plane, the slowly changing management brain: the route registry, policies (auth, rate limits), and published specs, updated rarely by humans or CI. It configures the data plane. becomes L01

Data plane, the hot path: the gateway proxy handling live traffic, millions of requests a second, latency critical, touched on every single request. becomes L01

Gateway architecture.

Fail closed, the policy of refusing traffic when a dependency is down, used for auth: never admit unauthenticated traffic just because a dependency blipped. becomes L02

Fail open, the policy of allowing traffic when a dependency is down, used for quota checks: better to serve briefly unmetered than take the whole API down because a store like Redis blipped. becomes L02

Gateway, the single reverse proxy door every request walks through, so auth, rate limiting, and logging happen once at the door instead of N times inside N services. becomes L02

Gateway pipeline, the gateway's ordered stages (terminate TLS, match route, authenticate, authorize, rate limit, transform request, proxy, transform response, log) run as a security and efficiency gradient: reject the cheapest to reject, most dangerous requests first. becomes L02

East west traffic, service to service traffic inside the trust boundary, governed at scale by a service mesh rather than a single central gateway. becomes L02

North south traffic, traffic from outside clients crossing the trust boundary to reach a service; what a classic central API gateway guards. becomes L02

Reverse proxy, a server that sits in front of backend services and forwards requests to them on the client's behalf; the mechanism a gateway is built from. becomes L02

Service mesh, the east west equivalent of a gateway: instead of one central door, a proxy sidecar rides beside every service instance applying the same pipeline concepts (auth, retries, tracing) in a distributed rather than centralized topology. becomes L02

Sidecar proxy, the per instance proxy (e.g. an Envoy sidecar) that a service mesh runs alongside every service, enforcing policy without a central choke point. becomes L02

AuthN & AuthZ at the edge.

401 Unauthorized, the status code meaning "I don't know who you are", an authentication failure. becomes L03

403 Forbidden, the status code meaning "I know who you are and you're not allowed", an authorization failure. becomes L03

API key, a static shared secret string used as a credential; simple, revoked by rotation, good for server to server or low sensitivity calls, or as a first onboarding step. becomes L03

aud claim, the JWT claim naming which API the token was minted for; checking it stops a token stolen from one service from being replayed against another. becomes L03

Authentication, proving who is calling; answered before authorization, and a valid identity by itself grants no permission. becomes L03

Authorization, deciding what an already identified caller may do; conflating this with authentication is the classic edge security bug. becomes L03

Capability token, an unforgeable grant to exactly one action on one resource; the token itself is the authority, with no ambient permission beyond it. becomes L03

Confused deputy problem, where a privileged middleman is tricked into misusing its own authority on a caller's behalf; sidestepped by capability tokens, which hold only the narrow authority actually granted. becomes L03

exp claim, the JWT claim marking the token's expiry; checking it stops replay of old tokens. becomes L03

iss claim, the JWT claim naming the issuing authority; checking it stops tokens minted by a rogue issuer from being trusted. becomes L03

JWT, a signed token carrying identity, scopes, and expiry, verified by the gateway against the issuer's public key; the workhorse credential for public APIs. becomes L03

Local verification, validating a JWT's signature against a cached public key with no network call; fast and scales trivially, but a token stays valid until it expires and can't be instantly revoked. becomes L03

mTLS, mutual TLS, where both client and server present certificates; the strongest mutual proof of identity, ops heavy to run, common for service to service traffic. becomes L03

OAuth2, the framework behind signed, scoped, expiring tokens (typically JWTs) issued by an authorization server and verified by the gateway. becomes L03

Scope checking, the coarse authorization the gateway performs by reading the scopes carried in a token (e.g. rejecting a write route if the write scope is absent); fine grained, row level checks stay in the owning service. becomes L03

Token introspection, validating a token by calling the auth server on every request; gives instant revocation at the cost of a network round trip in the hot path. becomes L03

Rate limiting & quotas.

429 Too Many Requests, the status code returned when a rate limit or quota is exceeded, ideally paired with and the headers. becomes L04

Distributed rate limiting, enforcing one limit across multiple gateway instances; naive in memory counters per instance let a client multiply its effective limit by the instance count, so a shared store is required. becomes L04

Fixed window, counting requests per fixed clock interval (e.g. per minute); the naive baseline, flawed because a burst at the end of one window plus a burst at the start of the next can double the effective rate while each window looks compliant. becomes L04

Leaky bucket, requests enter a queue that drains at a constant rate, smoothing output regardless of arrival spikes; used to protect a fragile upstream that must never exceed a fixed throughput. becomes L04

Plan tiering, applying the same rate limiting machinery keyed by the client's plan (free, pro, enterprise) looked up from the control plane registry, so limits differ by what the client pays for. becomes L04

Quota, a long term cap on cumulative usage (e.g. 100k requests/month), governing fairness, capacity planning, and monetization rather than instantaneous protection. becomes L04

Rate limiting, a short term cap on request flow (e.g. 10 requests/second), protecting the system from bursts and abuse. becomes L04

RateLimit headers, the response headers (, ) that tell a well behaved client its ceiling, what's left, and when the window refreshes, so it can self throttle before being rejected. becomes L04

Redis sorted set, the data structure behind the standard distributed sliding window implementation: score is a Unix timestamp, member is a per request nonce; prune, insert, and count are pipelined into one round trip shared across every gateway instance. becomes L04

Retry After, the response header on a 429 telling the client when to try again, in seconds or an HTTP date. becomes L04

Sliding window, counting requests in the trailing N seconds from now, with no fixed boundary to game; strict trailing window fairness. becomes L04

Token bucket, a bucket of tokens that refills at a fixed rate, with each request spending one; deliberately burst friendly, since idle time banks capacity a client can spend all at once. becomes L04

Versioning & deprecation.

Breaking change, a contract change a client's existing code can't survive: removing or renaming a field, narrowing a type, adding a required input, tightening validation, or changing an error code's meaning. Requires a new version and a runway. becomes L05

Canonical model, the single internal shape every API version's request maps into (and every response maps back out of) via the translation layer, so multiple versions can share one data store. becomes L05

Consumer migration tracking, using gateway analytics to see exactly who is still calling an old version, turning "is it safe to remove v1?" into a concrete, named list of remaining callers. becomes L05

Content negotiation, expressing the API version via the Accept header's media type (e.g. ); reuses real HTTP negotiation machinery but is more work for clients and routers to construct and parse. becomes L05

Contract test, a CI check that diffs a proposed schema against the published one and blocks the deploy if it matches a breaking change rule; the automated gate that lets an API evolve for years without breaking last year's client. becomes L05

Deprecation header, the response header on a deprecated version's responses stating when it was deprecated, making the retirement clock machine readable. becomes L05

Documentation drift, docs (or a spec) describing behavior the API no longer has; the trust destroying defect that generating everything from one spec is meant to make structurally impossible. becomes L05 / L07

Non breaking change, a contract change existing clients survive unmodified: an optional field, a new endpoint, a widened type, or an optional query param. Ships in place, no new version needed. becomes L05

Successor version link, the header on a deprecated response, a machine readable pointer to the replacement version. becomes L05

Sunset header, the response header (per RFC 8594) stating the exact date a deprecated version stops responding, so monitoring can parse it and auto alert. becomes L05

Translation layer, the adapters that map each version's request/response shape to and from one canonical model over one shared data store; the thing that stops "we versioned" from rotting into "we run two databases." becomes L05

URL prefix versioning, expressing the version boundary in the path; unambiguous on every request and trivial for the gateway to route on path alone, which is why it's the most common choice. becomes L05

Version header, expressing the API version via a request header (e.g. ) instead of the URL; keeps URLs clean but requires every client to remember the header and the router to inspect it. becomes L05

Version state machine, the states every API version moves through deliberately: Preview becomes Active becomes Deprecated becomes Sunset becomes removed. becomes L05

Observability & analytics.

API analytics, the business facing view the gateway produces for free: which consumers call which endpoints how often, feeding capacity planning, deprecation tracking, usage based billing, and product decisions. becomes L06

Correlation ID, a unique ID the gateway stamps on a request and passes downstream in a header, carried by every log line and trace span for that request, so one search returns the whole request's record across every service. Also called a trace ID. becomes L06

Distributed tracing, the practice (standardized by OpenTelemetry) of each hop emitting a span sharing a common trace ID, so the spans assemble into a waterfall showing which hop ate the latency or failed. becomes L06

Error budget, the allowed failure implied by an SLO (100% − SLO), spent deliberately: ship risky changes while budget remains, freeze changes when it's exhausted. becomes L06

Logs, discrete, timestamped events answering "what happened in this exact event"; full detail, expensive at volume, no built in trend view. becomes L06

Metrics, cheap aggregate numbers over time answering "how much / how often"; drive dashboards and alerts but are blind to any single request's story. becomes L06

Operational monitoring, the health facing view the gateway also produces for free: error rates, latency, saturation, feeding alerts, SLOs, and incident response. becomes L06

p99 latency, the 99th percentile response time; used instead of the mean because the mean hides the tail, a 50ms mean with a 3s p99 means one user in a hundred has a terrible time. becomes L06

RED method, the metric shortlist for a request driven API: Rate (requests/sec), Errors (failed requests/sec), Duration (latency as a distribution, p50/p95/p99, never just the mean). becomes L06

SLI, a service level indicator: a measured signal, e.g. the fraction of requests served under 200ms. becomes L06

SLO, a service level objective: the target set on an SLI, e.g. 99.9% of requests under 200ms over 30 days. becomes L06

Span, one hop's timed record within a distributed trace, sharing the trace's correlation ID with every other span in the same request. becomes L06

Trace ID, see Correlation ID. becomes L06

Traces, one request followed across every hop (gateway becomes auth becomes service becomes DB), answering "where did the time or failure go"; the only pillar that spans hops. becomes L06

Developer portal & catalog.

API catalog, a governance facing, searchable inventory of every API in the org, owner, version state, SLOs, dependencies, spec, answering "does an API for this already exist?" and "what breaks if I change this?" becomes L07

Code first, generating the API spec from annotated code rather than writing the spec first; faster for internal APIs where you own both ends and the contract isn't a negotiated commitment. becomes L07

Design first, writing the spec before any code and reviewing the contract with consumers, then generating server stubs from it; the governance gate that catches breaking changes before code exists, best for public and partner APIs. becomes L07

Developer portal, the consumer facing product surface of an API: reference docs, try it console, self serve key issuance, onboarding guides; optimized for time to first successful call. becomes L07

Mock server, a server spun up directly from the spec that lets consumers integrate against realistic responses before the real API is finished. becomes L07

Onboarding funnel, the measurable path from landing on the portal to a first successful call to full integration; each step's drop off is measurable, and the north star metric is time to first successful call. becomes L07

Spec as single source of truth, the practice of authoring one OpenAPI or AsyncAPI file from which docs, the try it console, client SDKs, the mock server, and the gateway's own validation config all regenerate, so nothing can drift out of sync. becomes L07

Time to first successful call, the north star onboarding metric: how long it takes a new developer to go from landing on the portal to a successful API call. becomes L07

Try it console, an interactive, spec generated UI that lets a developer send a real request to the API from within the docs. becomes L07

Traffic management & resilience.

Backpressure, signaling upstream that a system is at capacity so callers slow down or fail fast, rather than the system silently degrading under load it can't handle.

Blue green deployment, running two full environments and flipping all traffic to the new one at once, with the ability to flip back instantly if it misbehaves. becomes L08

Bulkhead, isolating resource pools (threads, connections) per dependency so one saturated dependency can't drain the pool every other path needs. becomes L08

Canary release, routing a small slice of traffic (e.g. 1% becomes 5% becomes 25% becomes 100%) to a new version while watching its error rate and latency, ramping only if metrics hold and auto rolling back the instant they don't. becomes L08

Circuit breaker, a state machine that, after N consecutive failures to a dependency, stops calling it for a cooldown window so callers fail fast instead of piling up on a doomed request. becomes L08

Feature flag, a runtime switch that decouples deploy from release: code ships dark and is enabled per cohort without a redeploy. becomes L08

Graceful degradation, serving a cached or partial result when the fresh path is down, so users get something rather than an error page. becomes L08

Half open state, the circuit breaker state after its cooldown elapses, where exactly one probe request is let through: success returns the breaker to closed, failure sends it back to open. becomes L08

Idempotency key, a client supplied identifier attached to a write so a retried request with the same key is recognized and not double applied; the precondition that makes retrying a non GET operation safe. becomes L08

Jitter, randomizing the delay before a retry so that many clients failing at once don't all retry in lockstep. becomes L08

Load shedding, deliberately dropping the lowest value traffic (e.g. bulk or anonymous callers) under genuine overload, so a majority of users are served well instead of everyone being served badly. becomes L08

Progressive delivery, the umbrella practice of never flipping all traffic to new code at once, covering canary releases, blue green deployment, and feature flags. becomes L08

Retry with backoff, retrying a failed request after a transient failure, with the delay growing exponentially between attempts (and randomized via jitter) rather than retrying immediately. becomes L08

Thundering herd, the failure mode where many clients, having failed at the same moment, retry in lockstep and re crush a dependency just as it starts recovering; prevented by adding jitter to backoff. becomes L08

Timeout, a cap on how long a caller waits for a dependency; without one, a single slow upstream hangs every caller and the hang cascades. becomes L08

Where to go next.
Concepts, the eight rungs these terms belong to, in order, with the throughline connecting them.
Rubric, self assessment against the same eight rungs.
High level lesson, the whole arc in one continuous read.
