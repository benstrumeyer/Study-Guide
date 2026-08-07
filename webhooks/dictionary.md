# Webhooks — Dictionary

**2xx acknowledgment** — An HTTP response in the 200-299 range that the receiving endpoint sends back to tell the provider "I got this delivery." The provider treats a 2xx as success and stops retrying that attempt.

**async processing** — Doing the actual work (updating a database, sending an email, etc.) after the webhook has already been acknowledged, usually via a queue and a separate worker, so the slow part doesn't hold up the HTTP response.

**at-least-once delivery** — The delivery guarantee most webhook providers offer: an event will be delivered one or more times, never zero (barring permanent failure), but the same event may arrive twice. Consumers must be built to tolerate duplicates.

**at-most-once delivery** — A weaker guarantee where an event is delivered zero or one times — if delivery fails, it's simply lost. Rare for webhooks because providers usually prefer duplicates over silent loss.

**callback URL** — The URL a consumer registers with a provider as the destination for event notifications; the provider POSTs to this URL whenever a subscribed event occurs.

**circuit breaker** — A pattern where the provider stops sending requests to an endpoint after it fails repeatedly, to avoid wasting resources hammering a dead or broken receiver, instead of retrying forever at full volume.

**consumer** — The system receiving webhook events; it exposes an endpoint, verifies each incoming request, and processes the event.

**constant-time comparison** — A way of comparing two secret values (like a computed signature vs. the one in the request) that takes the same amount of time regardless of where the strings first differ, so an attacker can't use response-time differences to guess the secret byte by byte.

**dead-letter queue** — A holding area for events that failed delivery (provider side) or failed processing (consumer side) after exhausting retries, so they aren't silently dropped and can be inspected or replayed later.

**dedupe store** — The storage (e.g., a database table or cache) that holds seen event IDs or idempotency keys, used to check "have I already processed this?" before doing work.

**deduplication** — The act of detecting and discarding/ignoring a webhook event that has already been processed, using its event ID or idempotency key, so at-least-once delivery doesn't cause the same action to happen twice.

**delivery attempt** — A single HTTP request the provider makes to try to deliver one event to one endpoint; a given event may have multiple delivery attempts if earlier ones fail.

**delivery log** — A record of every delivery attempt for every event, including timestamps, response codes, and response bodies, kept by the provider so both sides can debug delivery problems.

**delivery observability** — The overall ability to see what's happening with webhook deliveries — success rates, latencies, failure reasons, retry counts, per-endpoint health — typically surfaced via dashboards or logs on the provider side.

**delivery timeout** — The maximum time the provider waits for a response before treating the attempt as failed and moving on to retry logic, even if the endpoint might still be processing.

**endpoint** — The consumer's HTTP server address (the callback URL) that receives webhook POST requests.

**endpoint disabling** — A provider automatically turning off (pausing) deliveries to an endpoint that has been failing consistently, usually after a circuit-breaker threshold, until the owner fixes it and re-enables it.

**event** — A single occurrence in the provider's system (e.g., "invoice.paid") that triggers a webhook notification.

**event-carried state transfer** — A pattern (fat payload) where the event itself carries enough state that the consumer never needs to call back to the provider's API to get more information — the notification IS the data.

**event ID** — A unique identifier assigned to each event, used by consumers to detect duplicate deliveries and by providers to track delivery status.

**event type** — A label categorizing what kind of event occurred (e.g., "user.created", "payment.failed"), used by consumers to route the payload to the right handler and by subscriptions to filter which events to receive.

**event versioning** — Tagging events with a schema version so providers can evolve payload structure over time without silently breaking consumers that expect the old shape.

**exactly-once delivery** — A guarantee that an event is delivered and processed exactly one time, no duplicates and no loss. Essentially unachievable over an unreliable network for true delivery; in practice "exactly-once processing" is faked by combining at-least-once delivery with idempotent consumers.

**exponential backoff** — A retry strategy where the wait time between retry attempts grows exponentially (e.g., 1s, 2s, 4s, 8s...) so a struggling endpoint isn't bombarded with immediate retries.

**fan-out** — A provider delivering the same event to many subscribed endpoints (one event, many consumers), or a consumer distributing one received event to multiple internal handlers.

**fast ack** — The practice of a consumer's endpoint responding with a 2xx as fast as possible, before doing real processing, so the provider doesn't retry unnecessarily and the connection doesn't time out.

**fat payload** — A webhook payload that includes the full object/resource data relevant to the event, not just an identifier, so the consumer doesn't need to make a follow-up API call.

**freshness window** — The maximum age a signed timestamp is allowed to have for a request to be accepted; requests with a timestamp older (or newer) than this window are rejected as potential replays.

**HMAC (Hash-based Message Authentication Code)** — A cryptographic algorithm that combines a secret key with the request payload to produce a signature, letting the receiver verify both that the payload wasn't tampered with and that it came from someone who knows the shared secret.

**HTTP POST** — The HTTP method almost universally used to deliver webhooks, since it carries a request body (the event payload) to a specified URL.

**idempotency** — A property of an operation where performing it multiple times has the same effect as performing it once, so re-processing a duplicate webhook event doesn't cause duplicate side effects (like double-charging a customer).

**idempotency key** — A unique value (often the event ID) that a consumer uses to guarantee an operation is applied at most once, by checking/recording the key before executing the operation.

**jitter** — A small random amount of time added to retry delays (on top of exponential backoff) so that many failed deliveries retrying at once don't all hit the endpoint at the exact same moment.

**manual replay** — A tool or workflow that lets an operator re-trigger delivery of a specific past event (often one that landed in a dead-letter queue) on demand, after a bug is fixed or an outage resolves.

**message queue** — An intermediary system (e.g., SQS, RabbitMQ) that a consumer's fast-ack endpoint drops the event into, so a separate worker can process it asynchronously without the provider waiting.

**nonce** — A random, single-use value included in a request specifically to prevent replay — since it's never reused, a captured request replayed later can be detected and rejected.

**non-2xx retry signal** — Any response status outside 200-299 (or no response at all/timeout), which tells the provider the delivery attempt failed and should be retried according to its retry policy.

**ordering guarantee** — A promise (or lack thereof) about whether events will arrive at the consumer in the same order they occurred; most webhook systems offer none, so consumers can't assume event N arrives before event N+1.

**out-of-order delivery** — When events arrive at the consumer in a different sequence than they were generated, typically because of retries, parallel delivery workers, or network variance — a normal condition consumers must design for.

**payload** — The body of the webhook HTTP request; the actual data describing the event, usually JSON.

**per-endpoint secret** — A distinct signing secret issued for each registered callback URL/subscription, so compromising one integration's secret doesn't compromise others.

**provider** — The system sending webhook events; it owns the events, signs and delivers requests, and manages retries.

**push vs. poll** — Two ways to learn about changes in another system: push (webhooks) means the provider proactively notifies the consumer when something happens; poll means the consumer repeatedly asks "anything new?" Webhooks trade constant polling overhead for the provider needing reliable outbound delivery.

**raw body** — The exact, unparsed bytes of the incoming request body, which must be used (not a re-serialized/re-parsed version) when computing a signature for verification, since even whitespace differences change the hash.

**replay attack** — An attack where a previously valid, captured webhook request is resent later to trick the consumer into processing it again, exploiting the fact that a valid signature alone doesn't prove the request is new.

**retry** — A provider re-attempting delivery of an event after a previous attempt failed (non-2xx or timeout).

**retry budget** — The overall cap on how many retry attempts (or how much total time) a provider will spend trying to deliver a single event before giving up and routing it to a dead-letter queue.

**reverse API** — An informal way of describing webhooks: instead of the consumer calling the provider's API to ask for data, the provider calls the consumer's endpoint to push data — the API call direction is reversed.

**secret rotation** — The process of periodically replacing a signing secret with a new one, ideally with a grace period where both old and new secrets are accepted, to limit the damage if a secret leaks.

**seen-ID set** — The set of event IDs (or idempotency keys) a consumer has already processed, checked on each incoming event to decide whether to skip it as a duplicate.

**shared signing secret** — The secret key known to both provider and consumer, used to generate and verify HMAC signatures on webhook requests.

**signature** — The HMAC (or similar) value computed over a request's payload (and often a timestamp) using the shared secret, sent along with the request so the receiver can verify authenticity and integrity.

**signed timestamp** — A timestamp included in the payload and covered by the signature, used together with a freshness window to detect and reject replayed requests.

**SSRF allowlist** — A restriction on which URLs/IP ranges a provider will accept as callback URLs (and actually deliver to), preventing the webhook-registration feature from being abused to make the provider's servers send requests to internal/private network addresses (server-side request forgery).

**thin payload** — A webhook payload that contains only minimal information — typically an event type and an ID — requiring the consumer to call back to the provider's API to fetch full details.

**TLS** — Transport Layer Security; the encryption protocol (HTTPS) that webhook deliveries should always use so payloads and signatures can't be read or tampered with in transit.

**webhook** — An HTTP callback: a provider sends an HTTP POST request to a consumer-registered URL whenever a specific event occurs, notifying the consumer in near real time rather than making it poll for changes.

**webhook subscription** — The registration record tying a specific consumer endpoint (callback URL) to a set of event types they want to receive, along with its own signing secret and delivery settings.

**worker** — The process that pulls events off a message queue and performs the actual (often slow) processing after a webhook endpoint has already fast-acked the delivery.
