# L09 — Contracts Beyond Request/Response

## Intuition

Everything in L01 through L08 rests on one quiet assumption: there's a request, and there's a response. A consumer calls a provider, the provider answers, and a tool like Pact can sit in the middle — mocking the provider on the consumer side, replaying the recorded call on the provider side — because there's a concrete wire interaction to intercept and record. That assumption holds for REST, GraphQL, gRPC. It does not hold for a message dropped on a Kafka topic, an event published to SNS, or a job enqueued on RabbitMQ.

An event has no call to intercept. `order-service` publishes an `OrderPlaced` message and returns immediately — it doesn't know, and structurally *can't* know, who reads that message, when they read it, or whether they read it at all. Zero consumers, one consumer, or fifty consumers can subscribe to the same topic, and the producer's code never changes. This is the whole point of pub/sub: producer and consumer are decoupled not just in deploy schedule (which HTTP contracts already handle) but in *existence* — a topic can have subscribers the platform team has never heard of.

That decoupling is a feature for architecture and a liability for contract testing. If you don't know who's listening, you don't know whose expectations you're about to violate. And when you do need to change the shape of an event — not "can I ship this," but "how do I change something N independent teams depend on, none of whom report to me, none of whom I can force to deploy on my schedule" — you're not solving a contract-verification problem anymore. You're solving a coordination problem, and the artifact for that isn't a passing CI job. It's a deprecation timeline with real names, real dates, and a mechanism that actually enforces the deadline instead of a Slack message everyone forgets.

This lesson covers both halves: how consumer-driven contract testing extends to message boundaries via a schema registry, and how you sequence a genuinely breaking event-schema change across every consumer you know about — and the ones you don't, yet.

## What's actually happening

**Why the HTTP contract-testing mechanics don't transfer directly.** A Pact HTTP consumer test works because the consumer's real client code makes a real call against a mock server, and Pact records the request/response pair it observes. There's a wire interaction with a clear beginning and end. A message consumer doesn't make a call — it has a *handler function* that gets invoked, asynchronously, whenever the broker decides to deliver a message. There's no request to mock. So "message pact" tooling (Pact supports this under the name *asynchronous* or *message* pacts; the same idea exists in other CDC tools) shifts what gets recorded: instead of a request/response pair, the consumer test invokes its real handler function directly with a constructed message body, and the pact captures that body as the expectation. Provider verification then generates a real message using the producer's actual message-building code and checks it against every consumer's recorded body — same spirit as L06's provider verification, applied to a payload instead of an HTTP exchange.

**The schema registry becomes the primary safety net, not a secondary one.** In the REST world, a broker (L08) tracks specific consumer/provider version pairs and gates deploys on them — that only works because the broker knows who the consumers are. For events, a large fraction of "did I break someone" protection has nowhere to live except the schema itself, enforced mechanically at publish time. That's the job of a schema registry (Confluent Schema Registry is the canonical example for Kafka; AWS Glue Schema Registry and Azure Schema Registry play the same role elsewhere): every schema version gets registered against a *subject* (typically `<topic>-value`), and the registry enforces a **compatibility mode** before it will accept a new version:

| Mode | What it guarantees | Who it protects |
|---|---|---|
| `BACKWARD` | New schema can read data written with the *previous* schema | Consumers upgrading after the producer |
| `BACKWARD_TRANSITIVE` | New schema can read data written with *any* previous schema | Consumers on very old software, or replaying full history |
| `FORWARD` | Data written with the new schema can be read by the *previous* schema | Consumers who haven't upgraded yet, reading new data |
| `FULL` | Both BACKWARD and FORWARD hold | Either side can deploy first, safely |
| `NONE` | No check | Nothing — used deliberately, briefly, during an intentional break |

This is the mechanical, registry-enforced version of the backward/forward compatibility theory from L03. The difference is enforcement: an HTTP provider *could* ship a breaking change and just hope nobody notices until a contract test catches it. A schema registry in `BACKWARD` or `FULL` mode will hard-reject the registration outright — the producer's deploy fails at publish time, before a single message goes out with the bad shape. That's strictly more protection than CDC alone gives you, and it's protection that applies even against consumers the producer has never met.

**The anonymous-subscriber problem.** Unlike an HTTP provider, which can often enumerate real callers from access logs, API keys, or a gateway's request metrics, a Kafka topic (or SNS topic, or RabbitMQ exchange) does not require subscribers to register anywhere the producer can see. Anyone with read ACLs can start a consumer group and start reading. Kafka *does* give you a partial signal — consumer group IDs and their committed offsets are visible via `kafka-consumer-groups --describe` — but that only surfaces consumers using the consumer-group protocol. A stateless reader, an analyst's one-off `kafka-console-consumer` session, a Flink job doing a raw assign-and-seek, or another org's ETL pulling from a shared cluster won't necessarily show up. This means the L08 broker's core mechanism — "we know every consumer/provider version pair, so we can gate on it" — doesn't fully transfer. You compensate two ways: mechanically (the registry blocks incompatible schemas regardless of who's listening) and organizationally (you maintain your own consumer registry by policy, because the platform won't hand you one for free — this is the seed of L10's governance model).

**Replay changes what "migrated" even means.** An HTTP consumer that upgrades is done — the old code isn't running anymore. An event consumer that rebuilds its state from the beginning of a compacted topic will re-read messages produced *years* ago, in whatever shape they were written in at the time. If your consumer does full-history replays (common for materialized views, audit logs, or anything backed by a compacted topic), then an old schema shape isn't something you can fully retire just by changing what new messages look like — it's baked into every message already on disk. "Contract" in the expand-contract sense can mean "the producer stops emitting the old shape" without ever meaning "the old shape is fully gone from the topic." Plan for that distinction explicitly; it changes what your sunset mechanism can actually promise.

**Delivery semantics are part of the implicit contract too.** L01's framing — the contract is defined by what a real consumer depends on, not by provider intent — applies to more than field shape at a message boundary. At-least-once delivery (the default for most brokers, including Kafka with typical consumer configurations) means every consumer's handler will, eventually, see a duplicate of some message. A consumer that isn't idempotent has an implicit dependency on "this handler runs exactly once," which is a promise the broker never made and the schema can't express. Ordering is the same story: a topic with multiple partitions only guarantees order *within* a partition, not across the whole topic, so a consumer that assumes global ordering has an implicit contract with the producer's partitioning key that nobody wrote down. Neither a message pact nor a schema registry check catches either of these — they're shape-only tools. Treat delivery-semantics assumptions as contract requirements to state explicitly (in the AsyncAPI doc, in a README, in the consumer registry entry), not as something a passing contract test proves for you. Cross-reference resilience-failure-handling's idempotency lesson for how consumers should actually be built to survive this.

**What each check does and doesn't catch**, concretely, since it's easy to assume one tool covers everything:

| Check | Catches | Misses |
|---|---|---|
| Schema registry compatibility | Shape breaks against *any* consumer, known or not | Semantic drift, delivery-order assumptions, idempotency gaps |
| Message pact (consumer-driven) | A *specific known* consumer's real handler breaking on the new shape | Anyone not in the registered set of consumer pacts |
| Manual consumer registry / deprecation timeline | Coordination — who needs to move, by when | Nothing technical; it's a tracking artifact, not a test |
| Consumer-group lag / offset monitoring | Whether a *tracked* consumer group has stopped processing or is falling behind post-cutover | Stateless or non-group readers entirely |

No single row is sufficient alone. The artifact below uses at least the first three together, because each closes a gap the others leave open.

## The workflow

1. **Classify the change** using the same taxonomy as L02 — is this actually breaking, or does it just feel scary? A genuinely additive field with a sensible default is often safe under `BACKWARD` compatibility and needs no deprecation process at all.
2. **Design the expand shape.** Decide what the new field/structure looks like sitting *alongside* the old one, and confirm the registry will accept it under your subject's current compatibility mode before you write any code.
3. **Register the expand schema** and verify compatibility in CI (the registry's `/compatibility/subjects/.../versions/latest` check, or your registry client's equivalent) as a hard merge gate — this is non-negotiable, not advisory.
4. **Update the producer to dual-populate** old and new fields, and write the producer-side publish contract test that proves the real message-building code emits both.
5. **Build (or refresh) the consumer registry.** Combine every source you have: platform ACL grants, consumer-group offset audits, a service catalog, and asking in team channels. Mark it explicitly as best-effort, not guaranteed complete — the point isn't certainty, it's doing better than nothing and being honest about the gap.
6. **Get each known consumer to write or update their subscribe contract**, independently, on their own schedule, against the expand schema. Don't write these on their behalf — the value of a consumer-driven contract is that it comes from the team that actually knows what their handler depends on; a platform team guessing at five other teams' expectations reintroduces the hand-written-spec problem CDC exists to avoid (L05).
7. **Publish the deprecation timeline** — one document naming every consumer, an owner, a deadline, and the sunset mechanism — and socialize it loudly (ticket, channel post, migration guide with before/after code samples) rather than assuming people read the schema registry's changelog. If your AsyncAPI doc supports it, mark the deprecated field `deprecated: true` with a `x-sunset` date directly in the spec, so the deadline lives next to the schema, not only in a wiki page that goes stale:

```yaml
customerEmail:
  type: string
  deprecated: true
  x-sunset: "2026-07-15"
  description: Superseded by customerContacts, removed after the sunset date.
```
8. **Track migration status against the deadline** and escalate as it approaches — this is a project-management artifact now, not a CI job. A simple visible dashboard (even just the table from the artifact section, updated weekly) beats chasing status in DMs.
9. **Execute the sunset mechanism on the deadline**, using every available signal (consumer-group lag, verification results, direct confirmation) to sanity-check that it's actually safe. Prefer a canary cutover (a percentage of traffic or partitions first) over a single all-at-once flip, so a missed consumer surfaces as a partial, contained signal instead of a full outage.
10. **Handle stragglers with a pre-declared plan** — a documented exception with a new deadline for the one team that's behind, not an indefinite slip for everyone. Decide the rollback trigger and who can pull it *before* the deadline arrives, not while paged.

## Produce the artifact

**Scenario.** `order-service` publishes `OrderPlaced` events to the `order-events` topic. Today the schema carries a single `customerEmail` field. Product wants multi-channel contact (email, SMS, push) captured per order, so the field needs to become a `customerContacts` array. Five known consumers read this topic: `inventory-service`, `notification-service`, `fraud-service`, `loyalty-service`, and a Flink job on the data platform team.

**Schema v1 (current, registered as `order-events-value`):**

```json
{
  "type": "record",
  "name": "OrderPlaced",
  "namespace": "com.shop.events",
  "fields": [
    { "name": "orderId", "type": "string" },
    { "name": "customerEmail", "type": "string" },
    { "name": "items", "type": { "type": "array", "items": "string" } },
    { "name": "totalCents", "type": "long" }
  ]
}
```

**Schema v2 (expand phase) — adds `customerContacts`, keeps `customerEmail` nullable-with-default so it's still `BACKWARD` compatible:**

```json
{
  "type": "record",
  "name": "OrderPlaced",
  "namespace": "com.shop.events",
  "fields": [
    { "name": "orderId", "type": "string" },
    { "name": "customerEmail", "type": ["null", "string"], "default": null },
    { "name": "customerContacts", "type": { "type": "array", "items": {
        "type": "record", "name": "Contact",
        "fields": [
          { "name": "channel", "type": "string" },
          { "name": "value", "type": "string" }
        ]
      }}, "default": [] },
    { "name": "items", "type": { "type": "array", "items": "string" } },
    { "name": "totalCents", "type": "long" }
  ]
}
```

**CI gate — compatibility check before registration:**

```bash
curl -X POST -H "Content-Type: application/vnd.schemaregistry.v1+json" \
  --data @schemas/order-events-v2.avsc.json \
  http://schema-registry:8081/compatibility/subjects/order-events-value/versions/latest
# { "is_compatible": true }
```

**Producer-side publish contract test** — proves the *real* message-building code, not a hand-written example, satisfies the registered schema:

```typescript
// order-service/test/contracts/orderPlaced.publish.contract.test.ts
import { SchemaRegistry } from '@kafkajs/confluent-schema-registry';
import { buildOrderPlacedMessage } from '../../src/events/orderPlaced';

const registry = new SchemaRegistry({ host: process.env.SCHEMA_REGISTRY_URL! });

test('OrderPlaced message the producer builds matches the registered schema', async () => {
  const order = buildTestOrder();
  const message = buildOrderPlacedMessage(order); // actual producer code path, not a mock

  const encoded = await registry.encode(ORDER_PLACED_SCHEMA_ID, message);
  const decoded = await registry.decode(encoded);

  expect(decoded.customerEmail).toBe(order.email);            // old field, still populated
  expect(decoded.customerContacts).toEqual([
    { channel: 'email', value: order.email },
  ]);                                                          // new field, dual-populated
});
```

**Consumer-side subscribe contract** — `inventory-service` records what its real handler expects, reading the *new* field:

```typescript
// inventory-service/test/contracts/orderPlaced.subscribe.pact.test.ts
import { MessageConsumerPact, synchronousBody } from '@pact-foundation/pact';
import { handleOrderPlaced } from '../../src/handlers/orderPlaced';

const messagePact = new MessageConsumerPact({
  consumer: 'inventory-service',
  provider: 'order-service',
  dir: './pacts',
});

test('inventory-service can handle an OrderPlaced event', () => {
  return messagePact
    .expectsToReceive('an order placed event')
    .withContent({
      orderId: 'ord_123',
      customerContacts: [{ channel: 'email', value: 'a@b.com' }],
      items: ['sku_1', 'sku_2'],
      totalCents: 4599,
    })
    .verify(synchronousBody(handleOrderPlaced)); // the REAL handler, not a stub
});
```

**Provider-side verification** — `order-service`'s CI replays its real message-builder against every consumer pact published to the broker, including `inventory-service`'s:

```typescript
// order-service/test/contracts/orderPlaced.provider.verify.test.ts
import { MessageProviderPact } from '@pact-foundation/pact';
import { buildOrderPlacedMessage } from '../../src/events/orderPlaced';

new MessageProviderPact({
  provider: 'order-service',
  pactBrokerUrl: process.env.PACT_BROKER_URL,
  publishVerificationResult: true,
  providerVersion: process.env.GIT_SHA,
  messageProviders: {
    'an order placed event': () => buildOrderPlacedMessage(buildTestOrder()),
  },
}).verify();
```

Two independent checks, catching two different failure modes: the **schema registry check** catches "this change breaks compatibility for *anyone*, known or not" — the load-bearing one given the anonymous-subscriber problem. The **message pact** catches "this change breaks a *specific known consumer's* actual handler logic" — semantics the schema alone can't see (a field that's still a valid string but no longer means what `fraud-service` needs it to mean, for instance).

**The deprecation timeline** — the second half of the artifact, one document, socialized outside of CI:

| Consumer | Owner | Contact | Status | Reads `customerEmail` at | Deadline | Notes |
|---|---|---|---|---|---|---|
| inventory-service | Fulfillment | #team-fulfillment | Migrated (v2.3.0) | — | done 2026-06-10 | first mover, wrote the reference pact |
| loyalty-service | Rewards | #team-rewards | Migrated (v1.9.2) | — | done 2026-06-22 | |
| notification-service | Growth | #team-growth | In progress | `handleOrderPlaced.ts:41` | 2026-07-15 | blocked on their own SMS-provider migration |
| fraud-service | Trust & Safety | #team-trust-safety | Not started | `riskScorer.py:88` | 2026-07-15 | highest risk — scores partly on email domain |
| analytics-pipeline (Flink job) | Data Platform | #team-data-platform | Unknown / unresponsive | reads raw Avro, field unclear | 2026-07-15 (hard) | found via consumer-group offset audit, never self-registered — escalate |

**The sunset mechanism** — what actually enforces 2026-07-15, not what we hope happens:

1. **2026-07-14**, producer stops populating `customerEmail` behind a feature flag, canaried at 5% of partitions first.
2. **2026-07-15**, flag flips to 100% if no alert fired. `customerEmail` is now always `null` on new messages (still schema-legal — it's nullable).
3. **Monitoring**: dashboard on `analytics-pipeline`'s consumer-group lag and its downstream job's null-rate for the field; a spike or error triggers a page to #team-data-platform, not a silent data-quality regression discovered a month later.
4. **Rollback plan**: if any known consumer breaks post-cutover, re-enable the flag immediately for all traffic, extend that one team's deadline as a documented exception, leave already-migrated consumers alone.
5. **After 2 weeks clean**, contract phase completes: a new schema version removes the `customerEmail` field definition entirely (still `BACKWARD` compatible, since dropping an optional field with a default is a safe removal), and the AsyncAPI doc drops the `deprecated: true` / `x-sunset` annotation that had been marking it since the expand phase.

## Pitfalls

- **Treating registry compatibility as a complete contract test.** It validates shape, not semantics. A field can stay a technically-valid string long after it stops carrying real data, and no compatibility check will flag that `fraud-service`'s risk score silently degraded. This is L04's "what a schema can never capture," applied at the worst possible moment — during a migration, when you most need to know something broke.
- **Trusting your consumer list is complete.** Consumer-group offsets only surface consumers using that protocol. Stateless readers, ad hoc scripts, and other teams' direct-ACL jobs won't appear. Say so explicitly in the deprecation doc, and back it with a technical fallback (lag/error monitoring) rather than assuming the table is exhaustive.
- **No real deadline because there's no natural enforcement point.** An HTTP provider can just 404 an old endpoint on a day they choose. An event producer can keep a field "alive" forever because "someone might still read it," and nobody ever forces the decision. Get a staff-eng or leadership sponsor to own the date, or it slips indefinitely — this is exactly the mandate L10 covers.
- **Forgetting replay/rebuild consumers.** A consumer that rebuilds its whole state from topic history will hit old-shape messages produced years ago, regardless of what new messages look like today. Either backfill the topic (rewrite/recompact with the new shape) or accept the consumer's reading code must stay tolerant of the old shape indefinitely — that's a real, permanent cost, not a rounding error.
- **Skipping either the registry check or the message pact.** They catch different failure modes — one protects against unknown consumers, one against known consumers' actual logic. Running only one leaves exactly the gap the other was covering.
- **Wrong deploy order across independent teams.** The producer must ship the expand schema and start dual-populating *before* any consumer is asked to read the new field — the same backward/forward ordering constraint from L03, just now spread across N teams on N different release calendars instead of one pipeline you control.
- **Duplicate/out-of-order processing masquerading as a contract bug.** If a consumer's migration involves reprocessing (a consumer-group reset, a replay), at-least-once delivery and reordering can produce bugs that look like schema mismatches but are really idempotency gaps — cross-reference resilience-failure-handling before assuming the schema is at fault.
- **One deadline, wildly different blast radii, and using that as an excuse to let everyone slip.** `fraud-service` missing the deadline is a revenue/risk incident; an internal dashboard missing it is an annoyance. They can share the same hard date — don't let the low-stakes consumers' casualness become cover for the whole migration dragging.
- **Assuming the schema registry's compatibility mode is set correctly in the first place.** A subject accidentally left in `NONE` mode (common right after a registry migration, or on a topic nobody's touched the config for) will happily accept a breaking change with zero warning — the entire mechanical safety net this lesson leans on only works if the mode is actually enforced. Audit subject configs, don't assume them.

## Terms used

- **Message pact / asynchronous contract**: a Pact-style consumer expectation recorded against a message body and the real handler function, instead of an HTTP request/response pair.
- **Schema registry**: centralized, versioned store for topic schemas (Avro/Protobuf/JSON Schema) that enforces a compatibility mode at registration time (see L04 for schema formats generally).
- **Compatibility mode** (`BACKWARD` / `FORWARD` / `FULL` / `NONE`, plus `_TRANSITIVE` variants): the registry-enforced rule for which changes are accepted against prior schema version(s); the mechanical enforcement of L03's backward/forward theory.
- **Subject**: the registry's named, versioned schema stream for a topic, conventionally `<topic>-value` / `<topic>-key`.
- **Anonymous-subscriber problem**: the pub/sub property that a topic's consumers aren't necessarily known to the producer or platform team, unlike an HTTP provider that can often enumerate real callers.
- **Consumer registry** (event context): an out-of-band, policy-maintained catalog of who reads a given topic, compensating for what the broker won't tell you natively.
- **Expand-contract (event schema)**: the additive-then-migrate-then-remove pattern from database migrations, applied to event schemas — dual-population, N independent consumer migrations on their own schedules, then removal.
- **Deprecation timeline**: the artifact naming every known consumer, an owner, a migration deadline, and the sunset mechanism that actually enforces it.
- **Sunset mechanism**: the concrete technical trigger — a flag flip, a schema version bump, a compatibility-mode change — that stops supporting the deprecated shape, as distinct from a soft announcement nobody acts on.
- **Replay / rebuild consumer**: a consumer that reprocesses a topic's full or compacted history, meaning retired schema shapes can resurface long after every known team has "migrated."
- **Log compaction / retention**: topic configuration determining whether old-shape messages persist indefinitely, which bounds what a schema change can ever fully retire versus permanently accommodate.

## Going deeper

- L03 *Compatibility Has Two Directions* — the deploy-ordering theory this lesson enforces mechanically via registry compatibility modes.
- L04 *Schemas Are the Artifact, Not the Contract* — schema formats (Avro/Protobuf/AsyncAPI) and what schema still can't capture, which is exactly what bites you mid-migration here.
- L05 *Consumer-Driven Contracts* and L06 *Provider Verification* — the synchronous-world originals of the message-pact and provider-verification pattern used above.
- L08 *The Broker and Can-I-Deploy* — why that model assumes a known set of consumers, and why that assumption doesn't survive contact with an anonymous topic subscriber.
- L10 *Architecting Contract Testing Across an Organization* — where a consumer registry and deprecation SLAs stop being one team's spreadsheet and become mandated platform policy.
- ../message-queues/_index.md — delivery semantics, consumer groups, and compaction/retention mechanics referenced throughout this lesson.
- ../distributed-systems/_index.md — the broader eventual-consistency and coordination background behind "you can't force N teams to deploy in lockstep."
- ../api-design-beyond-rest/_index.md — AsyncAPI as the documentation-level contract artifact for event-driven APIs, including its native `deprecated` / sunset-date annotations.
- Confluent's Schema Registry compatibility documentation and Pact's message-pact documentation are the concrete tool references behind the artifact above.
