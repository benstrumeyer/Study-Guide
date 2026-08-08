# L07 — Reacting Instead of Calling — Event-Driven Architecture and Pipes-and-Filters

> **Stop asking. Start listening.** Event-driven systems announce what happened and let every interested party react in their own time — turning a fragile chain of direct calls into a resilient web of independent responders.

**Tier:** Advanced  ·  **Lesson handle:** Redesign a synchronous "place order → charge → email → ship" call chain as an event-driven flow; label each step as a command or an event, choose choreography or orchestration, and identify where eventual consistency now becomes visible to the user.

---

## Intuition

Imagine a city newsroom in the era of print. A breaking story arrives. The editor does not personally walk to the crime desk, then the photography desk, then the layout desk, then the press room, handing each one their instructions and waiting for a thumbs-up before moving to the next. That would be absurdly slow, and one bad conversation would stall the whole paper.

Instead, the editor pins the story to a shared bulletin board — the wire service — and goes back to work. The crime desk reads it and starts calling sources. The photography desk reads it and dispatches a shooter. Layout reads it and clears column space. The press room checks the board when it's time to run. Each desk acts on the same announcement, in its own time, without coordinating with the others. If the photography desk runs late, the press room doesn't freeze; it works on other stories until the photos arrive.

That bulletin board is a **message broker**. The announcement is an **event**. The desks are **consumers**. The editor never needed to know who was listening.

This is the core idea of event-driven architecture (EDA): a producer announces *what happened*, and any number of subscribers react independently. No direct coupling. No waiting in line. The bulletin board absorbs the timing mismatch between producer and consumer — a property called **temporal decoupling**.

Contrast this with the synchronous newsroom where the editor makes phone calls: she must know exactly which desk to call, what to ask, and she blocks until she gets an answer. That is a **command** — a direct instruction to a specific receiver that expects a result. Commands are fine for tight, synchronous interactions. Events are better when you want multiple, independent reactions, when you want the producer to be ignorant of its consumers, or when the consumers might not even exist yet.

Knowing when to use each is the craft of rung 7.

---

## What's Actually Happening

### Events vs. Commands: Not Just Naming

The distinction is more than vocabulary. A **command** says *do this* and implies intent toward a specific receiver. `ChargeCard(orderId, amount)` is a command. The sender cares who receives it and expects a success/failure response. Commands create tight coupling — the sender must know the receiver exists and what interface it exposes.

An **event** says *this happened* and implies nothing about who cares. `OrderPlaced { orderId, customerId, items, totalAmount, placedAt }` is an event. The sender has no idea whether one subscriber or fifty will act on it. Events model facts about the world; they are immutable records of something that occurred. A fact cannot be "cancelled" — you can only publish a compensating fact later (`OrderCancelled`).

This distinction matters deeply for system design. Commands map well to request/response APIs. Events map well to publish/subscribe systems. Mixing them carelessly — naming something an event but treating it like a command, or vice versa — produces the worst of both worlds.

### Publish/Subscribe and Message Brokers

The machinery that makes events flow is a **message broker** (also called a message queue or event bus, depending on the semantics). Producers **publish** messages to the broker. Consumers **subscribe** to receive messages. The broker handles routing, buffering, and delivery.

Brokers come in two broad shapes:

**Queue-based brokers** (RabbitMQ, Amazon SQS) deliver each message to exactly one consumer. This is work-queue semantics: if five worker processes subscribe, each message goes to one of them. Great for distributing load across identical workers. Less useful when multiple different services all need to see the same event.

**Log-based brokers** (Apache Kafka, Amazon Kinesis, Redpanda) store messages in an ordered, append-only log. Each consumer (or consumer group) maintains its own read pointer — called an **offset** — and reads the log at its own pace. A message is not deleted after one consumer reads it; it stays in the log for a configurable retention period. Every consumer group can independently replay from any offset. This makes log-based brokers ideal for events that multiple distinct services all need to process, and it enables powerful patterns like replaying history.

The tradeoff: queues are simpler and often cheaper for simple work distribution. Logs are more complex to operate but more powerful — they support multiple independent consumers, replay, and stream processing.

### Choreography vs. Orchestration

Once you have services communicating via events, you need a coordination strategy. Two approaches dominate, and choosing between them is one of the most consequential decisions in distributed systems design.

**Choreography** is the "emergent" approach. No central controller exists. Each service listens for events it cares about and publishes its own events when it finishes. The overall business process emerges from each service knowing its own role. In the order flow: the Inventory service listens for `OrderPlaced`, reserves stock, and publishes `StockReserved`. The Payment service listens for `StockReserved`, charges the card, and publishes `PaymentSucceeded`. The Shipping service listens for `PaymentSucceeded`, queues fulfillment, and publishes `OrderShipped`. The Notification service listens for `OrderShipped` and sends the email. Nobody is in charge; the flow just works.

Choreography strengths: services are maximally decoupled, each owns its own logic, adding a new participant (say, a fraud detection service listening for `OrderPlaced`) requires zero changes to existing services. It scales easily.

Choreography weaknesses: the overall business process is invisible. To understand the full flow, you have to read every service's subscription list. When something goes wrong — `OrderPlaced` was published but no email arrived three hours later — debugging requires tracing through distributed logs across multiple services. There is no single place to ask "what is the current state of order 42?" Error handling becomes a puzzle: who is responsible for compensating when a step fails?

**Orchestration** uses a central controller — called an **orchestrator** or **saga coordinator** — that explicitly drives the process. The orchestrator publishes commands (`charge-card`, `reserve-stock`, `queue-shipment`) and listens for response events. It knows the whole sequence, handles failures, and can trigger compensation steps. In the Saga pattern (more on this shortly), the orchestrator publishes compensating commands when a downstream step fails.

Orchestration strengths: the business process is visible in one place, debugging is simpler, error handling and compensation are centralized.

Orchestration weaknesses: the orchestrator becomes a coupling point. If you want to add a new step, you touch the orchestrator. It can become a bottleneck or a single point of failure if poorly designed. It also risks becoming a distributed monolith — all the logic sucked into one place.

In practice, teams often combine both: choreography for simple, independent reactions (notifications, analytics, audit logs), orchestration for complex multi-step transactions that need failure recovery (checkout, order fulfillment, account creation).

### Temporal Decoupling and Eventual Consistency

In a synchronous system, every step in a chain must succeed before the next begins, and the whole chain completes before the user gets a response. The user is waiting for all of it.

In an event-driven system, the producer returns immediately after publishing an event to the broker. The consumer processes that event asynchronously — it might happen a millisecond later or a second later depending on load. This is **temporal decoupling**: producer and consumer do not share the same moment in time.

The consequence for users is **eventual consistency**: the system's parts reach agreement eventually, not simultaneously. When a user places an order, the system might immediately show "order confirmed" (it wrote the order to the database and published the event). But the inventory has not yet been decremented, the email has not yet been sent, and the shipping label has not yet been queued — those happen asynchronously. Eventually, all parts of the system agree on the new state.

For most business processes, eventual consistency is perfectly acceptable and users do not notice it — an email arriving 500ms after the confirmation page is fine. But for some operations it is not acceptable: a bank transfer must not show "confirmed" until both accounts are updated. Designing event-driven systems means knowing which parts of your domain can tolerate eventual consistency and which cannot, and using different mechanisms for those that cannot.

### The Dual-Write Problem

Here is a trap that catches almost every team building their first event-driven system.

You have a service that, when an order is placed, must both: (a) write the order record to its database, and (b) publish an `OrderPlaced` event to the broker. You write the code naively:

```
db.save(order)
broker.publish("OrderPlaced", order)  // what if this fails?
```

The problem: these are two separate I/O operations. The database write and the broker publish are not atomic. If the database write succeeds but the broker publish fails (network blip, broker restart, process crash), the order exists in the database but no downstream service ever sees the event. If you reverse the order:

```
broker.publish("OrderPlaced", order)  // what if the db write fails?
db.save(order)
```

Now the event flies before the data is committed. A consumer might try to load the order from the database and find nothing.

You cannot solve this with a regular database transaction because the broker is a different system. This is the **dual-write problem**: reliably writing to two systems at once without a distributed transaction.

### The Outbox Pattern

The canonical solution is the **outbox pattern**. Instead of writing to both the database and the broker in one step, you write only to the database — but you write to two tables within a single transaction:

1. The `orders` table (your domain data).
2. An `outbox` table — a queue of events to be published, stored alongside your domain data.

Because both writes happen in one database transaction, they are atomic: either both succeed or neither does. No dual-write inconsistency.

A separate background process — sometimes called the **relay** or **dispatcher** — polls the outbox table, publishes events to the broker, and marks them as sent. If the relay crashes mid-publish, on restart it republishes any events not marked as sent. Consumers may receive the same event more than once — but that is a solvable problem (idempotent consumers, below).

An evolution of the outbox pattern is **change data capture (CDC)**, where instead of polling a dedicated outbox table, you tail the database's own write-ahead log (Postgres WAL, MySQL binlog) using a tool like Debezium. Any committed change in the database automatically generates an event stream. CDC eliminates the need for application code to manage the outbox table, though it introduces infrastructure complexity.

### At-Least-Once Delivery and Idempotent Consumers

Most reliable message brokers guarantee **at-least-once delivery**: the broker will deliver the message at least once, but may deliver it more than once (due to retries, crashes, network timeouts). The corollary is that your consumers must handle receiving the same message multiple times without incorrect side effects.

A consumer that can safely process the same message multiple times is called an **idempotent consumer**.

Achieving idempotency typically involves one of these strategies:

**Natural idempotency**: some operations are naturally safe to repeat. Setting a value is idempotent; incrementing a counter is not. Design domain operations to be idempotent where possible.

**Idempotency keys**: include a unique ID in every event (a UUID generated at event creation). Before processing, the consumer checks a `processed_events` table. If the event ID is already there, skip. If not, process and insert the ID. This check-and-process should be done in a single transaction so crashes mid-processing do not leave the event un-recorded.

**Conditional updates**: use database-level conditions. "Update shipping_status to 'shipped' WHERE current_status = 'pending'" — running this twice does nothing on the second run.

Idempotency is not optional in event-driven systems. Every consumer should assume it will receive duplicates.

### The Saga Pattern for Distributed Transactions

When a business operation spans multiple services and requires consistency, you need a way to handle partial failures gracefully. The **Saga** pattern breaks a long-running transaction into a sequence of local transactions, each publishing an event or command when it completes. If one step fails, the saga executes **compensating transactions** — actions that undo the effects of already-completed steps.

In the order example: if payment succeeds but inventory reservation fails, the saga must issue a refund. If shipping queuing fails after payment, it must refund and release inventory. Compensating transactions are domain-specific and often imperfect — a refund is not the same as if the charge never happened (bank processing delays, etc.) — which is why sagas are said to maintain **application-level consistency** rather than true ACID consistency.

Sagas can be choreography-based (each service publishes events that trigger the next) or orchestration-based (an explicit saga coordinator drives the steps and compensations). Orchestration-based sagas are generally easier to reason about when the failure/compensation logic is complex.

### Pipes-and-Filters / Pipeline Architecture

A closely related architectural style is **pipes-and-filters** (also called pipeline architecture). Here, a stream of data flows through a sequence of processing stages — **filters** — connected by **pipes** that carry data between them. Each filter reads input, transforms it, and writes output. Filters are independent; they do not call each other directly.

If you have worked with Unix shell pipelines (`cat logs.txt | grep ERROR | awk '{print $3}' | sort | uniq -c`), you have used pipes-and-filters. Each command is a filter; the `|` operator is the pipe.

In modern backend systems, pipeline architecture appears in:
- **ETL pipelines**: extract data from a source, transform it (clean, join, aggregate), load it into a destination.
- **Stream processing**: tools like Apache Flink, Apache Spark Streaming, or Kafka Streams process infinite streams of events through ordered filter stages — windowing, joining, aggregating.
- **Data ingestion pipelines**: a document enters as raw JSON, passes through a validation filter, an enrichment filter (add geo-IP data), a classification filter (spam/not spam), and lands in a search index.
- **Image/media processing**: upload an image, pass it through resize → watermark → CDN upload → thumbnail generation filters.

Pipes-and-filters and event-driven architecture share the same core idea: data flows through independent stages without direct coupling between them. The broker IS the pipe. The consumers ARE the filters. The terminology differs, but the principle is identical. When people say "event-driven," they usually mean the reactive, notification-focused flavor. When they say "pipeline," they usually mean a structured, sequential data transformation. In practice, modern stream-processing systems blend both.

### Stream Processing

Stream processing is the use of pipeline-style processing on unbounded, real-time event streams. Instead of loading a batch of records into memory and processing them (batch processing), stream processors handle events one by one (or in small windows) as they arrive.

Key concepts:
- **Event time vs. processing time**: an event might have occurred at 3:00pm (event time) but arrive at the processor at 3:02pm (processing time) due to network lag. Stream processors track both.
- **Windows**: to compute aggregates (sum, count, average) over an infinite stream, you slice the stream into finite chunks — fixed time windows ("every 5 minutes"), sliding windows ("trailing 5 minutes, updated every 1 minute"), or session windows ("group events until there's a 30-second gap").
- **Watermarks**: a signal to the processor that all events up to a given timestamp have likely arrived, enabling the processor to finalize windowed computations without waiting forever for late arrivals.

Apache Kafka with Kafka Streams or ksqlDB, Apache Flink, and Google Dataflow are the major stream processing platforms. Each has its own tradeoffs in throughput, latency, consistency guarantees, and operational complexity.

---

## The Workflow (copy this)

Follow this procedure any time you are designing or redesigning a flow for event-driven architecture.

**Step 1: Identify the domain events.**
Walk the business process end to end and name every significant state change as a past-tense fact. Not "place order" (an action) but `OrderPlaced` (a fact). Not "charge card" but `PaymentSucceeded` or `PaymentFailed`. Write each as a noun phrase in past tense, include the data it naturally carries.

**Step 2: Identify the commands.**
Anything that is a deliberate, directed instruction to a specific service is a command. `PlaceOrder(userId, items)` is a command — it comes from the user, directed at the Order service. `ChargeCard(orderId, amount, paymentMethod)` may be a command or may be triggered by an event depending on your design. Label each flow element explicitly as either a command or an event.

**Step 3: Draw the flow as a swimlane diagram.**
One lane per service. Time runs left to right. Commands appear as arrows between lanes (caller → receiver). Events appear as arrows into a broker (lane → shared channel → lane). This makes coupling visible.

**Step 4: Choose choreography or orchestration for each business process.**
If the process is simple (3 or fewer steps, failures don't require complex compensation), choreography is usually simpler. If the process has many steps, complex error paths, or business-critical consistency, lean toward orchestration or a saga coordinator.

**Step 5: Identify every dual-write site.**
Anywhere a service writes to its own database AND publishes an event, you have a potential dual-write. Plan to use the outbox pattern or CDC for each.

**Step 6: Plan for idempotency.**
For each consumer, define its idempotency strategy: natural, idempotency key table, or conditional update. Write this down — it is easy to forget.

**Step 7: Identify where eventual consistency surfaces to the user.**
After the producer publishes and returns, what does the user see? What does it say? What does it show? Is there a loading state, a polling mechanism, a websocket push? Document each point where the user might see state that has not yet propagated.

**Step 8: Define your compensation paths.**
For each step that has side effects (charge card, send email, reserve stock), write down what the compensating action is and who is responsible for triggering it.

---

## Produce the Artifact

Here is how to walk through the lesson handle: redesigning the synchronous `place order → charge → email → ship` chain as an event-driven flow.

### The Synchronous Starting Point

In the original synchronous design, the Order service does all of this in one HTTP request:

```
POST /orders

1. Validate order
2. Write order to DB
3. Call Payment service: ChargeCard(amount) — wait for response
4. Call Notification service: SendEmail(userId, "order confirmed") — wait
5. Call Fulfillment service: QueueShipment(orderId) — wait
6. Return 200 OK to user
```

This takes as long as the slowest step. If the email service is slow, the user waits. If the Fulfillment service is down, the whole order fails. Every service must be up simultaneously. Maximum coupling.

### Step 1 — Name Every Domain Event

Walk the chain and extract facts:

- `OrderPlaced` — the order record exists in the database; customer intent is captured.
- `PaymentSucceeded` — the card was charged successfully.
- `PaymentFailed` — the card was declined.
- `ConfirmationEmailSent` — the user received their confirmation email.
- `ShipmentQueued` — the fulfillment system has the order in its queue.
- `OrderShipped` — (later, when the package leaves the warehouse).

### Step 2 — Label Commands vs. Events

- `POST /orders` → **command** from the client to the Order service. ("Place this order for me.")
- `OrderPlaced` → **event** published by the Order service. ("An order happened.")
- `PaymentSucceeded` / `PaymentFailed` → **events** published by the Payment service.
- `ConfirmationEmailSent` → **event** published by the Notification service.
- `ShipmentQueued` → **event** published by the Fulfillment service.

Note: internally, the Payment service might receive a command (`ChargeCard`) from an orchestrator, or it might listen for the `OrderPlaced` event. That depends on whether you choose choreography or orchestration — next step.

### Step 3 — Choose the Coordination Strategy

For this flow, let's think through both options.

**Choreography option:**

```
Client → [Command] → Order service
Order service writes order + publishes [OrderPlaced] event
  ↓ (via broker)
Payment service listens → charges card → publishes [PaymentSucceeded]
  ↓ (via broker)
Notification service listens for [PaymentSucceeded] → sends email → publishes [ConfirmationEmailSent]
Fulfillment service listens for [PaymentSucceeded] → queues shipment → publishes [ShipmentQueued]
```

This is elegant for the happy path. But consider: if payment fails, the Order service needs to know to mark the order as failed. Who tells it? The Payment service publishes `PaymentFailed`. The Order service must also subscribe to that. Now the Notification service needs to listen for `PaymentFailed` to send a "sorry, your payment failed" email. The logic is scattered across all services.

```mermaid
sequenceDiagram
    participant Order as Order Service
    participant Bus as Event Bus
    participant Payment as Payment Service
    participant Notify as Notification Service
    participant Fulfill as Fulfillment Service

    Order->>Bus: publish OrderPlaced
    Bus->>Payment: OrderPlaced
    Payment->>Bus: publish PaymentSucceeded
    Bus->>Notify: PaymentSucceeded
    Bus->>Fulfill: PaymentSucceeded
    Notify->>Notify: send confirmation email
    Fulfill->>Fulfill: queue shipment
```

*Choreography: no service knows the whole flow, each just reacts to the event it cares about.*

**Orchestration option (saga coordinator):**

```
Client → [Command] → Order service
Order service writes order + publishes [OrderPlaced] event
  ↓
Saga Coordinator receives [OrderPlaced], starts orchestrating:
  1. Sends [Command: ChargeCard] to Payment service
  2. Receives [PaymentSucceeded] → sends [Command: SendConfirmationEmail] to Notification service
  3. Receives [EmailSent] → sends [Command: QueueShipment] to Fulfillment service
  4. Receives [ShipmentQueued] → updates order status to "confirmed"
  If [PaymentFailed]: → sends [Command: SendPaymentFailedEmail] → updates order status to "failed"
```

```mermaid
sequenceDiagram
    participant Order as Order Service
    participant Saga as Saga Coordinator
    participant Payment as Payment Service
    participant Notify as Notification Service
    participant Fulfill as Fulfillment Service

    Order->>Saga: OrderPlaced
    Saga->>Payment: ChargeCard command
    Payment-->>Saga: PaymentSucceeded
    Saga->>Notify: SendConfirmationEmail command
    Notify-->>Saga: EmailSent
    Saga->>Fulfill: QueueShipment command
    Fulfill-->>Saga: ShipmentQueued
    Saga->>Order: update status to confirmed
```

*Orchestration: one coordinator knows the whole sequence and can trigger compensation if any step fails.*

For this particular flow, orchestration is the better choice. The order fulfillment process has a clear sequence, has failure handling that requires compensation (if payment fails, nothing else should happen), and the business cares deeply about the consistency of the outcome. The orchestrator gives you visibility and control.

Use choreography for the simple, fire-and-forget reactions: analytics events, audit log writes, cache invalidations — things that don't require compensation and don't need to be sequenced.

### Step 4 — Apply the Outbox Pattern

The Order service now writes to the database and publishes an event. That's a dual-write. The fix:

```
BEGIN TRANSACTION
  INSERT INTO orders VALUES (...)
  INSERT INTO outbox (event_type, payload, status)
         VALUES ('OrderPlaced', '{...}', 'pending')
COMMIT

// background relay process:
SELECT * FROM outbox WHERE status = 'pending'
FOR EACH row:
  broker.publish(row.event_type, row.payload)
  UPDATE outbox SET status = 'sent' WHERE id = row.id
```

The Payment service and Notification service have similar dual-write concerns — the same pattern applies to each.

### Step 5 — Plan Idempotency

The Saga Coordinator might send `ChargeCard` twice (crash after publish, retry on restart). The Payment service must handle this: include `orderId` as an idempotency key. Before charging, check if an `orderId` already appears in `payment_attempts`. If so, return the existing result.

The Fulfillment service receives `QueueShipment`. If received twice, it might try to create two shipments. Fix: unique constraint on `order_id` in the `shipments` table. The second insert fails silently.

### Step 6 — Identify Eventual Consistency Visible to the User

This is where you must be honest about what the user sees versus what is actually complete:

| User action | What the user sees immediately | What is actually complete | What is still pending |
|---|---|---|---|
| Submit order | "Order confirmed!" (200 OK) | Order record in DB, outbox entry | Payment, email, shipment queuing |
| After ~1 second | Order status page shows "payment processing" | Payment service processing | Email, shipment queuing |
| After ~2-3 seconds | Order status page shows "preparing shipment" | Payment succeeded, email sent | Shipment queue confirmation |

The user sees eventual consistency at the order status page. You have two options for keeping it fresh: periodic polling (the frontend polls `/orders/:id` every 2 seconds) or a websocket/SSE channel where the saga coordinator pushes status updates as each step completes. The latter is more elegant but more complex to build.

This is the UX cost of eventual consistency: you must design the UI to communicate uncertainty gracefully. "Order confirmed" actually means "we have your request; payment is being processed." Whether to be fully transparent about this or to hide it behind optimistic UI is a product decision, but the architect must surface this tradeoff to the team.

---

## Pitfalls

**1. Naming events like commands.**
You call your event `SendEmail` instead of `OrderConfirmed`. Now every subscriber must know your intent. When a new subscriber (analytics) reads `SendEmail`, it wonders: was an email actually sent? What do we track?
*Fix:* Name all events in past tense, describing what happened in the domain. `OrderConfirmed`, `PaymentSucceeded`, `UserDeactivated`. Reserve imperative names for actual commands.

**2. Putting too much logic in events.**
Your `OrderPlaced` event contains a pre-computed `discountedTotal` that only makes sense to the Payment service. Now every other subscriber gets confusing data, and the Payment service is beholden to the Order service's calculation logic.
*Fix:* Events should carry only factual state — the raw data about what happened. Let each consumer derive the domain logic it needs from that raw data. If a consumer needs enriched data, consider an event-carried state transfer: include all the fields consumers are likely to need, but avoid embedding one service's business logic.

**3. Skipping the outbox pattern on the first write.**
"The broker is reliable enough; we'll add the outbox later if it becomes a problem."
*Fix:* There is no "later" for data loss. The dual-write window is tiny but real, and when production data goes missing it is an emergency. The outbox is a 30-line addition to the service at write time. Do it from the start.

**4. Not planning for idempotency until duplicates appear in production.**
Every event-driven system with at-least-once delivery will eventually deliver duplicates. If consumers are not idempotent, the result is double charges, duplicate emails, or double-shipped orders.
*Fix:* For every consumer you build, explicitly decide and implement its idempotency strategy before going to production. Idempotency key tables add one indexed lookup per message — the cost is negligible.

**5. Choreography for complex multi-step processes.**
You choose choreography for a 7-step order fulfillment saga because it feels cleaner. Six months later, the business wants to add a fraud check between payment and shipping. You now have to find every service that listens for `PaymentSucceeded` and figure out which ones should now wait for `FraudCheckPassed` instead.
*Fix:* For processes where sequence matters, failure handling is complex, or the business will frequently need to insert new steps, choose orchestration. Save choreography for genuinely independent reactions.

**6. Ignoring the observability problem.**
You build a choreographed system and a customer calls support: "My order says confirmed but I never got an email." Where do you look? Which service? Which log?
*Fix:* Add a correlation ID to every event and command — a single UUID generated when the original action occurs (the HTTP request, the user's click) and threaded through every downstream message. With a good correlation ID and centralized log aggregation, you can reconstruct the full history of any request across services.

**7. Letting the saga coordinator become a God object.**
Your saga coordinator starts handling payment logic, inventory rules, and notification templates because it is already orchestrating everything.
*Fix:* The coordinator should only know the sequence and error handling. All business logic stays in its respective service. The coordinator sends commands and reacts to events; it does not do the work itself.

**8. Overlooking consumer group management.**
You add a new service that should receive `OrderPlaced` events. You create its consumer, but forget to create a dedicated consumer group for it. It accidentally joins an existing consumer group and only receives a fraction of the events.
*Fix:* Every distinct service that consumes from a topic gets its own consumer group, ensuring it sees a full, independent stream of messages.

---

## Terms Used

- **Event**: An immutable record of something that happened in the domain. Past-tense, factual, no implied receiver. Example: `OrderPlaced`.
- **Command**: A directed instruction to a specific service requesting an action. Has an implied receiver and expects a response. Example: `ChargeCard`.
- **Message broker**: Infrastructure that receives messages from producers and delivers them to consumers. Handles routing, buffering, and delivery guarantees. Examples: RabbitMQ, Apache Kafka, Amazon SQS/SNS.
- **Queue**: A broker primitive that delivers each message to exactly one consumer. Work-queue semantics.
- **Topic / log**: A broker primitive (Kafka's model) that stores an ordered, append-only log readable by multiple independent consumer groups.
- **Publish/subscribe (pub/sub)**: A messaging pattern where producers publish to a topic and any number of consumers subscribe independently.
- **Consumer group**: A set of consumers sharing a subscription to a topic. Each message is delivered to one member of the group. Different groups each receive all messages independently.
- **Offset**: In log-based brokers, a consumer's read position in the topic's log. Each consumer group tracks its own offset.
- **Temporal decoupling**: The property of a pub/sub system where producers and consumers do not need to operate at the same time.
- **Eventual consistency**: A consistency model where, given no new updates, all parts of a distributed system will eventually reach agreement, but intermediate states may be inconsistent.
- **Choreography**: A coordination approach where no central controller exists; each service reacts to events and publishes its own.
- **Orchestration**: A coordination approach where a central orchestrator directs other services by issuing commands and listening for their responses.
- **Dual-write problem**: The challenge of atomically writing to two different systems (e.g., database and message broker) without a distributed transaction.
- **Outbox pattern**: A solution to the dual-write problem: write domain data and pending events to the same database in one transaction; a relay process then publishes events from the outbox table to the broker.
- **Change data capture (CDC)**: A technique that reads a database's write-ahead log to generate a stream of change events, eliminating the need for an explicit outbox table.
- **At-least-once delivery**: A message broker guarantee that a message will be delivered one or more times; duplicates are possible.
- **Exactly-once delivery**: A stronger guarantee (rare and expensive) that a message is delivered precisely once. Kafka Transactions provide exactly-once semantics within the Kafka ecosystem.
- **Idempotent consumer**: A consumer that can safely process the same message multiple times without incorrect side effects.
- **Idempotency key**: A unique identifier included with a message, used by the consumer to detect and skip already-processed messages.
- **Saga pattern**: A design pattern for managing distributed transactions by breaking them into a sequence of local transactions with corresponding compensating transactions for failure scenarios.
- **Compensating transaction**: A business operation that undoes the effects of a previously completed step in a saga.
- **Pipes-and-filters**: An architectural style where data flows through a sequence of independent processing stages (filters) connected by pipes (channels).
- **Stream processing**: Real-time processing of an unbounded stream of events, typically through pipeline-style filter stages.
- **Event time**: The time at which an event actually occurred in the domain.
- **Processing time**: The time at which an event is processed by the stream processor.
- **Window**: A bounded slice of a stream used to compute aggregates over finite subsets of an infinite stream.
- **Watermark**: A signal in stream processing indicating that all events up to a given event timestamp have likely arrived, enabling finalization of windowed computations.
- **Correlation ID**: A UUID threaded through all events and commands that stem from a single originating action, enabling end-to-end request tracing across services.
- **Consumer group offset**: The tracked read position of a consumer group within a topic partition, used for at-least-once resumption after restart.

---

## Going Deeper

**Before moving to the next rung, practice these:**

1. **Implement the outbox pattern end to end.** Build a minimal service that writes to a Postgres database and an outbox table in a single transaction. Write a relay process that polls the outbox and publishes to a local Kafka or RabbitMQ instance. Deliberately crash the service mid-publish and verify the relay retries correctly.

2. **Build a choreographed vs. orchestrated version of the same flow.** Take any three-step business process. Build it both ways. Notice what the saga coordinator code looks like vs. the individual service subscription handlers. Which was easier to add a new step to?

3. **Force yourself to handle duplicates.** Set your broker or relay to re-deliver every message at least twice. Write a consumer with no idempotency guard and watch it fail. Then add an idempotency key table and watch it handle duplicates cleanly.

4. **Trace a flow end to end.** Add a correlation ID to every message in your test system. Write a query that reconstructs the full timeline of a single order by joining log lines on the correlation ID.

5. **Read:** "Enterprise Integration Patterns" by Hohpe and Woolf — the canonical taxonomy of messaging patterns (many of the patterns you used today were named here). For Kafka specifically, "Designing Event-Driven Systems" by Ben Stopford is concise and practical.

---

You now understand why systems react instead of calling, how to route that reaction safely through brokers and pipelines, and how to handle the consistency and delivery guarantees that make async systems trustworthy. The concepts here — events as first-class domain facts, temporal decoupling, safe delivery, idempotency — apply at every scale from a two-service side project to a platform serving millions.

**The next rung — Serverless and Function-as-a-Service (L08) — takes the event-driven ideas you just mastered and pushes them to their logical extreme.** If a consumer is just a function that reacts to an event, what if you didn't have to manage the process that runs that function? What if the infrastructure scaled that function from zero to ten thousand instances and back to zero, and you paid only for the milliseconds it ran? Serverless is event-driven architecture with the operational model stripped down to its barest form — you bring the function, the cloud brings everything else. L08 will show you where that model shines, where it falls apart, and how it interacts with the stateful, brokered systems you designed here.
