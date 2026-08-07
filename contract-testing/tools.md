---
title: "Contract Testing — Consumer-Driven Contracts & API Compatibility: Tools"
tags: [contract-testing, pact, consumer-driven-contracts, api-compatibility, testing, study-guide, tools]
---

# Contract Testing: Tools — The Staff Engineer's Instrument Panel

> The instruments that turn "we think these two services still agree" into a machine-checked fact — what each one answers, how a staff engineer actually drives it, and the question it can never answer.

Contract testing is unusual among testing disciplines: the interesting failures live *between* two codebases that no single test suite owns, and the truth you're chasing is distributed across a broker, a schema, and whatever's actually deployed right now. So the toolbox isn't one test runner — it's a small constellation of instruments, each answering a different slice of "are these two things still compatible, and is it safe to move." Knowing which one to reach for under pressure is most of the job.

This page assumes the vocabulary from [the concepts ladder](./concepts.md) and [the dictionary](./dictionary.md) — pact files, provider states, backward/forward compatibility, the broker, `can-i-deploy`. If a term here feels thin, that's where it's defined in full.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Pact (pact-js / Pact4J / pact-go / PactNet)** | "Does the real provider honor exactly what this consumer records that it needs?" | Any synchronous HTTP/RPC boundary between independently-deployed services where the consumer's usage is the source of truth |
| **Pact Broker / PactFlow** | "Which (consumer version, provider version) pairs are verified compatible, in which environment?" | The moment you have more than one consumer, more than one environment, or any deploy you don't want to gate on a shared staging box |
| **`can-i-deploy`** | "Given everything already live in the target environment, is *this* version safe to ship right now?" | As a hard gate in the deploy pipeline, immediately before promotion to an environment |
| **Schema-diff linters (openapi-diff, `buf breaking`, graphql-inspector)** | "Did this change to the spec break the taxonomy of compatibility?" | On every PR that touches an OpenAPI/protobuf/GraphQL schema, as a fast pre-flight before the heavier Pact machinery |
| **Schema registry (Confluent Schema Registry + Avro/Protobuf)** | "Is this new event schema compatible with what subscribers already read — and who's even subscribed?" | Async/event boundaries where there's no request to intercept and the consumers are an open set |
| **Provider-state harness (test DB seed, WireMock/nock/MSW, fake clock)** | "Can I put the real provider into the exact precondition the consumer assumed?" | Inside provider verification — the setup layer that makes replayed interactions meaningful |
| **Broker webhooks + CI wiring** | "When a *new* pact lands, does the provider re-verify without a human noticing?" | Once contract testing is load-bearing enough that stale verifications become the risk |

## Core tools, deeply

### Pact (the consumer test + provider verifier)

**What it is.** Pact is two halves of one framework. On the consumer side it intercepts the calls your real client code makes against a mock provider and records them as a *pact file* — the literal request/response pairs, plus matching rules (this field is a number, this array is any length). On the provider side, the verifier replays each recorded interaction against your real running application and diffs the real response against the recorded expectation. `pact-js`, `Pact4J`, `pact-go`, and `PactNet` are language bindings over the same shared specification, so a JavaScript consumer and a Java provider interoperate through the same pact file.

**How a staff engineer actually uses it.** The tutorial teaches you to write a consumer test and feel clever. The staff move is to treat the pact as *the minimum you depend on, not a mirror of the API*. You deliberately record only the fields your consumer reads and the interactions it actually makes — because every field you record is a field you've now made the provider responsible for keeping forever. Over-recording turns a tolerant reader into a brittle one and drags the provider into breaking on changes your consumer never cared about. You also lean hard on matching rules instead of literal values: match `price` as *a number*, not as `999`, or your pact fails every time the provider's test fixture drifts by a cent, teaching everyone to ignore red.

**One power move.** Wire the provider verifier as a fast local npm/gradle/go task (`pact:verify` or equivalent) pointed at the developer's own running instance, so a provider engineer can find out they broke `checkout-web` in two seconds at their desk — before they push, before CI, before it's anyone else's problem. The gate lives in CI; the *feedback* should live on the laptop.

**Its blind spot.** Pact verifies shape and the specific behaviors a consumer recorded. It says nothing about behaviors nobody recorded — ordering guarantees, idempotency, rate limits, the side effect that a `POST` actually charged a card, or whether latency tripled. A green pact is "the provider returns what this consumer's data-reading code expects," not "the integration is correct." Semantics that live outside the request/response shape (see [L04](./lessons/L04-schemas-are-the-artifact-not-the-contract.md)) are simply out of frame.

### Pact Broker / PactFlow (the memory)

**What it is.** The broker is the coordination substrate — a service that stores published pacts and verification results, tags them by branch and environment, and exposes the graph of who-verified-what. PactFlow is the hosted commercial version with extra governance features; a self-hosted Pact Broker is the open-source core. Without it, verification is a local pass/fail with no memory, and you're back to hoping.

**How a staff engineer actually uses it.** The broker is not a dashboard you look at — it's the *system of record that deploys query*. The staff framing is: the broker is where "compatible" stops being a belief in someone's head and becomes a queryable fact keyed by environment. You make sure every consumer publishes its pact tagged with its git branch, every provider publishes its verification result with its git SHA, and every deploy *records itself* to the broker so the environment view reflects reality. The broker is only as trustworthy as the deploy-recording discipline behind it; a broker that doesn't know what's actually in production gives confidently wrong answers.

**One power move.** Configure broker webhooks so that when a consumer publishes a *new* pact, the provider's verification pipeline fires automatically — even though the provider's code didn't change. This closes the gap where a consumer adds a new expectation and nobody re-checks the provider against it until the next unrelated provider PR, weeks later.

**Its blind spot.** The broker only knows what you tell it. It cannot see a service someone deployed by hand outside the pipeline, a consumer that talks to the provider without a pact, or a version that was rolled back manually without recording it. Its picture of "what's live" is a reported picture, and every unreported deploy is a lie it will repeat with total confidence into a `can-i-deploy` answer.

### `can-i-deploy` (the gate)

**What it is.** A CLI check, run against the broker, that answers one precise question: given the versions of everything currently deployed to the target environment, is *this specific version* of my service verified-compatible with all of them? It returns pass/fail and a table of the pairs it checked. It's the mechanism that replaces "deploy to shared staging and pray" with a deterministic pre-deploy assertion.

**How a staff engineer actually uses it.** As a *blocking* step in the pipeline, positioned immediately before promotion, with the environment named explicitly (`--to-environment production`, in Pact's CLI terms). The staff nuance is understanding what a *pass* and a *no-data* both mean: a pass means every relevant pair was checked and matched; a "no verification results" answer is not a pass — it means the broker has never been told these two versions are compatible, and treating that as green is how you ship a break. Fail closed on missing data, never open.

**One power move.** Gate not just the provider's deploy but the *consumer's* deploy too. Teams reflexively gate the provider ("don't ship a server that breaks a client") and forget the symmetric case: a consumer that starts depending on a new field can't safely go live until a provider version that supplies it is actually deployed. Running `can-i-deploy` on both sides catches the deploy-order trap from [L03](./lessons/L03-compatibility-two-directions-deploy-order.md).

**Its blind spot.** It answers "is this pair *verified* compatible," which is only as good as your verification coverage. If a consumer under-recorded its pact, `can-i-deploy` will happily green-light a deploy that breaks the un-recorded behavior. It's a coordination gate, not a correctness oracle — it trusts the pacts completely.

### Schema-diff linters (openapi-diff, `buf breaking`, graphql-inspector)

**What it is.** Tools that mechanically diff two versions of a schema artifact and classify each change against the breaking/non-breaking taxonomy from [L02](./lessons/L02-breaking-vs-non-breaking-taxonomy.md). `openapi-diff` handles OpenAPI, `buf breaking` handles Protobuf, `graphql-inspector` handles GraphQL SDL. They encode the rules ("removing a field is breaking; adding an optional one is not") so a machine flags violations before a human reviews the PR.

**How a staff engineer actually uses it.** As the *cheap fast gate that runs before the expensive one*. Pact verification needs a running app, a database, provider states — it's heavy. A schema diff runs in seconds against two files. The staff move is to run the linter first on every schema-touching PR so obvious breaks (someone deleted a field, tightened a type, made an optional field required) die instantly with a clear message, and the heavyweight consumer-driven verification is reserved for catching what a static diff can't — namely, *which consumers actually depend on the thing that changed*.

**One power move.** Configure the linter to diff against the schema version *currently deployed in production*, not against the previous git commit. Diffing against `HEAD~1` tells you what this PR changed; diffing against what's live tells you what's actually dangerous to ship, which is a different and more useful question when multiple PRs are in flight.

**Its blind spot.** A schema diff is consumer-blind. It can tell you a field was removed; it cannot tell you whether any live consumer reads that field. It will flag a "breaking" change to a field nobody uses (safe in reality) and cannot flag a semantic break that keeps the shape identical (a field that now means cents instead of dollars — see the false trails in [debug.md](./debug.md)). Shape, not usage; structure, not meaning.

### Schema registry (Confluent Schema Registry + Avro/Protobuf)

**What it is.** For async/event boundaries there's no synchronous request to intercept, so Pact's model doesn't fit cleanly. A schema registry stores and versions the schemas attached to message topics and enforces a compatibility mode (backward, forward, or full) on producers and consumers at publish/read time. Avro and Protobuf are the usual on-the-wire formats; the registry is the gatekeeper that rejects an incompatible schema evolution before it can poison a topic.

**How a staff engineer actually uses it.** The critical decision is choosing the *compatibility mode per topic* deliberately, because it encodes who is allowed to deploy first. `BACKWARD` compatibility (new schema can read old data) lets consumers upgrade before producers; `FORWARD` (old schema can read new data) lets producers move first; `FULL` demands both. Picking the mode is really picking your deploy-order freedom, which is the [L03](./lessons/L03-compatibility-two-directions-deploy-order.md) idea wearing event-shaped clothes. See [L09](./lessons/L09-contracts-beyond-request-response.md) for the full async treatment.

**One power move.** Set the topic's compatibility mode to match the actual population of subscribers and *fail the producer's build* when it tries to register an incompatible schema — so the break is caught at the producer's CI, not scattered across every consumer's dead-letter queue hours later when the poison message lands.

**Its blind spot.** The registry enforces schema-shape compatibility, but on an event boundary it fundamentally does not know *who is subscribed*. A synchronous consumer-driven contract records a specific consumer's needs; a registry just guards the schema against an anonymous, open-ended set of readers. It cannot tell you that the analytics team quietly started consuming your topic last quarter and depends on a field you're about to drop.

### The provider-state harness (seed / stub / freeze)

**What it is.** Not one tool but a category: the setup machinery that puts the real provider into the precondition a recorded interaction assumes. Direct test-database seeding for data-existence states, network-boundary stubbing (WireMock, nock, MSW) for downstream-service states, and a controllable clock (fake timers) for time-dependent states. This is the layer [L06](./lessons/L06-provider-verification.md) shows in depth.

**How a staff engineer actually uses it.** They match the mechanism to the state and refuse the shortcut. A data state seeds the *real* persistence layer the app queries, not an in-memory flag the handler sets and the app never reads — the number-one way teams fake themselves into a false pass. A downstream-dependency state is stubbed at the network boundary so verification stays hermetic. A time-dependent state freezes the clock, because "subscription renewed in the last 24h" is a coin flip otherwise and forgetting it is the top cause of flaky verification.

**One power move.** Treat the provider-state registry as a *shared, owned artifact* the moment you have a second consumer. Parameterize states (`"order {id} exists with {count} line items"`) instead of letting literal strings multiply, and give the registry an owner — because unmanaged, it sprawls into the thing teams quietly disable rather than untangle, which is the seed of the governance problem in [L10](./lessons/L10-org-wide-contract-governance.md).

**Its blind spot.** A state handler proves the provider behaves correctly *for the precondition you constructed*. If your construction is subtly unrealistic — a seeded row that a real production write would never produce — you can verify green against a state that can't actually occur, and the bug hides in the gap between your fixture and reality.

## Choosing under pressure

**"A consumer's PR is red — the verifier says the provider doesn't honor its pact."** Read the verifier's diff first; it names the exact interaction and JSON path. Do not touch the provider yet. Decide whether the consumer recorded something it doesn't actually need (fix the over-strict pact) or whether the provider genuinely changed (that's a real break, escalate to a deploy-order decision). The instrument that answers "is this a real break" is the diff itself — it's already telling you.

**"Someone touched an OpenAPI/proto/SDL file."** Schema-diff linter first, always — it's seconds and catches the obvious. If it's clean, that only means the *shape* is compatible; you still need Pact verification to learn whether a live consumer depends on the specific thing that changed. Fast gate, then the real one.

**"We're about to deploy and want to know if it's safe."** `can-i-deploy` against the target environment, fail-closed on missing data. Not staging, not a smoke test, not vibes — the broker already knows what's live and what's verified. If it says no-data, that's a no, not a maybe.

**"It's an event/message boundary, not an HTTP call."** Schema registry with a deliberately-chosen compatibility mode, not Pact — there's no request to intercept. The question shifts from "does the provider honor this consumer" to "is this schema evolution compatible with what any subscriber could already be reading," and the registry is the tool built for that shape. [L09](./lessons/L09-contracts-beyond-request-response.md) is the map.

## Setup that pays rent

The staff instinct: the incident is not the time to add the instrument. Everything below is configured *before* you need it, so that when a break happens the tooling is already answering.

- **A broker that knows what's actually deployed.** A broker nobody records deploys into is a broker that lies. Wire deploy-recording into the pipeline on day one — every promotion records the version to its environment — so `can-i-deploy`'s picture of production is real, not aspirational. This is the single highest-leverage piece of setup; without it every downstream answer is guesswork.

- **`can-i-deploy` as a blocking gate, failing closed.** Add it to the pipeline before you have your first cross-team break, configured so that *missing* verification data blocks the deploy rather than waving it through. Retrofitting a gate after a bad deploy is how you learn to fail closed the expensive way.

- **Schema-diff linting on every schema PR.** The cheap gate belongs in CI from the first schema commit, diffing against what's live in production. It costs seconds and it stops the embarrassing class of break (deleted field, tightened type) before the heavy machinery ever runs.

- **Broker webhooks for re-verification.** Configure them early so a *new pact* from any consumer automatically re-triggers provider verification. Without this, verification silently goes stale the moment a consumer adds an expectation between provider changes, and staleness is invisible until it isn't.

- **A parameterized, owned provider-state registry.** Before the second consumer arrives, decide the naming convention (lowercase, present tense, parameterized) and name an owner. State-handler sprawl is not a big-bang failure; it's the slow accretion that makes the suite un-runnable, and the cheapest time to prevent it is when there's only one consumer to set the pattern.

- **A local fast-verify path for provider developers.** Expose the verifier as a one-command local task pointed at the developer's own instance, established as the norm before the team's muscle memory forms around "push and wait for CI." Feedback that arrives in seconds at the desk is what makes the whole discipline feel like a help instead of a tax.

- **Explicit per-topic compatibility modes on every event stream.** For async boundaries, set the registry's compatibility mode consciously at topic creation — it encodes deploy-order freedom, and the default is rarely the one you'd choose on purpose.

## See also

- [./concepts.md](./concepts.md) — the concepts ladder these tools operationalize
- [./debug.md](./debug.md) — the debugging playbook for when these instruments disagree with reality
- [./lessons/L06-provider-verification.md](./lessons/L06-provider-verification.md) — the verifier and provider-state harness in full
- [./lessons/L08-the-broker-and-can-i-deploy.md](./lessons/L08-the-broker-and-can-i-deploy.md) — the broker and the deploy gate, deep
- [../testing-in-ci/_index.md](../testing-in-ci/_index.md) — the CI-gating mechanics these tools plug into
- [../microservices/_index.md](../microservices/_index.md) — the deployment-independence that makes these tools necessary at all
