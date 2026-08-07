# Decoupling: Serverless, Queues, and Event-Driven Glue

> **The blast-radius principle**: when a downstream service fails or slows down, a decoupled system absorbs the shock — the queue backs up, not the user-facing call stack.

**Tier:** Intermediate  ·  **Lesson handle:** Build an async pipeline with no servers — API Gateway → producer Lambda → SQS → consumer Lambda → dead-letter queue — then prove downstream failure backs up the queue instead of dropping work.

---

## Intuition

Think about a busy restaurant kitchen. When the front-of-house takes an order, it doesn't stand next to the grill waiting for the food to cook. The server writes the ticket, slaps it on the rail, and goes back to the dining room. The kitchen processes tickets at its own pace. If the kitchen gets slammed and backs up, the dining room keeps taking orders — the tickets stack up on the rail. If the kitchen burns a dish, the ticket doesn't vanish; it stays there for a retry. The two parts of the operation are **decoupled**: they communicate through a shared, durable medium, and neither side's failure immediately destroys the other's ability to function.

That rail is SQS. The server is your producer Lambda. The kitchen is your consumer Lambda. API Gateway is the host stand that takes the initial guest request.

Without decoupling, your architecture looks like this: a caller makes an HTTP request, your service does all the work synchronously, and the caller waits. If downstream processing is slow (writing to a database, calling a third-party API, generating a report), the HTTP connection stays open. If the downstream service is down, the request fails. If traffic spikes tenfold, your service either falls over or you've had to provision for peak load at all times. Every one of those problems is a coupling problem.

Decoupling replaces that synchronous chain with an asynchronous pipeline. The caller gets an immediate acknowledgment ("I received your request"), and the work happens separately, at the pace the system can handle, with automatic retries and a safety net for messages that keep failing.

This rung introduces the AWS primitives that make decoupling practical: Lambda (code that runs in response to events, with no servers to manage), SQS (durable message queues), SNS (broadcast fan-out), EventBridge (content-based event routing), and the API Gateway surface that ties them together for HTTP-facing workloads.

```mermaid
sequenceDiagram
    participant Client
    participant APIGW as API Gateway
    participant Producer as Producer Lambda
    participant Queue as orders-queue (SQS)
    participant Consumer as Consumer Lambda
    participant DLQ as orders-dlq

    Client->>APIGW: POST /orders
    APIGW->>Producer: invoke (synchronous)
    Producer->>Queue: SendMessage
    Producer-->>APIGW: 202 Accepted
    APIGW-->>Client: 202 Accepted
    Queue->>Consumer: poll & deliver batch
    alt processing succeeds
        Consumer->>Queue: DeleteMessage
    else fails repeatedly
        Queue->>DLQ: move after maxReceiveCount
    end
```

**The caller gets its 202 the instant the message hits SQS — everything downstream, success or failure, happens outside the request path.**

---

## What's Actually Happening

### Lambda: The Execution Model

Lambda is not a server. It is an **execution environment** that AWS manages on your behalf. You give Lambda a function — a zip file or container image containing code and a handler entrypoint — and it runs that code in response to events: an HTTP request, a message on a queue, a file uploaded to S3, a scheduled cron expression, or a direct invocation.

The key concepts:

**Execution environment lifecycle.** When Lambda receives an invocation and no warm environment is available, it provisions a new micro-VM, downloads your code, runs the language runtime initialization (the part outside your handler), and then calls your handler. This is a **cold start**. Subsequent invocations that reuse the same environment skip initialization and only pay for handler execution — this is a **warm invocation**. Cold starts add latency ranging from tens of milliseconds (small Node.js or Python functions) to several seconds (large JVM functions). Cold start initialization time has been billed at execution rates since August 2025, which has real cost implications for Java and C# workloads.

**Concurrency model.** Lambda is inherently concurrent — each simultaneous invocation gets its own execution environment. Your account has a default soft limit of **1,000 concurrent executions per region** across all functions. This is the single most important Lambda quota to understand. Hitting it doesn't cause errors immediately; Lambda throttles new invocations with a 429 TooManyRequests response. You can request a limit increase. You can also set **reserved concurrency** on a function (guaranteeing it gets up to N environments) and **provisioned concurrency** (which pre-warms environments to eliminate cold starts entirely for latency-sensitive paths).

**Invocation modes.** Lambda can be invoked three ways:
- **Synchronous**: the caller waits for the response. API Gateway uses this by default. You get the return value back in the HTTP response.
- **Asynchronous**: Lambda places the event in an internal queue and immediately returns 202 to the caller. A separate internal poller processes it. Built-in retry behavior: Lambda retries async invocations up to twice on failure, then optionally routes failures to a dead-letter queue or a Lambda Destination.
- **Polling / Event source mapping**: Lambda polls a source (SQS, Kinesis, DynamoDB Streams, Kafka) on your behalf, batches records, and invokes your function. This is the mechanism for SQS-triggered Lambda.

**Execution role.** Every Lambda function assumes an IAM role at invocation time. This is the function's identity: it controls what AWS APIs the function can call. A function that reads from S3 and writes to DynamoDB needs a role with those permissions and nothing more. Getting this wrong is the most common Lambda security mistake (too-broad roles, often `AdministratorAccess` because "it worked in dev").

### SQS: Durable Queuing

SQS is a fully managed message queue. Producers write messages; consumers read them. The critical mechanics:

**Visibility timeout.** When a consumer reads a message, SQS hides it from other consumers for the visibility timeout duration (default 30 seconds, maximum 12 hours). The consumer is expected to process the message and delete it before the timeout expires. If it fails to delete — because the consumer crashed, threw an exception, or ran out of time — the message becomes visible again and another consumer can pick it up. This is the mechanism that makes SQS an at-least-once delivery system: the same message can be delivered multiple times. Set visibility timeout to roughly 6x your expected processing time. If your Lambda typically takes 10 seconds, set 60+ seconds.

**Standard vs. FIFO queues.** Standard SQS queues deliver messages at-least-once with best-effort ordering. FIFO queues deliver messages exactly-once within the deduplication window (5 minutes by default, configurable up to 12 hours) and in strict order within a message group. FIFO throughput is lower — up to 3,000 messages/second with batching — and FIFO queues cost more. Use FIFO only when ordering or exactly-once semantics are a genuine business requirement, not as a default.

**Dead-letter queues (DLQ).** A DLQ is just another SQS queue that receives messages that couldn't be processed successfully after a configured number of attempts. You configure a `maxReceiveCount` on your source queue; when a message's `ReceiveCount` exceeds that value, SQS moves it to the DLQ. The default is 10; a reasonable production value is 3–5, depending on how deterministic your failure modes are. DLQs should be in the same account and region as the source queue. They are your primary diagnostic tool when messages fail silently.

```mermaid
stateDiagram-v2
    [*] --> Available: producer SendMessage
    Available --> InFlight: consumer receives\n(visibility timeout starts)
    InFlight --> Deleted: consumer deletes\nbefore timeout expires
    InFlight --> Available: timeout expires,\nno delete (ReceiveCount++)
    Available --> DeadLetterQueue: ReceiveCount > maxReceiveCount
    Deleted --> [*]
    DeadLetterQueue --> [*]
```

**A message loops between Available and InFlight until it's deleted or exhausts maxReceiveCount, at which point it's exiled to the DLQ.**

**Lambda event source mapping for SQS.** When you add SQS as a trigger on a Lambda function, Lambda's internal poller long-polls the queue and delivers batches to your function. Default batch size is 10 (maximum 10,000 for standard queues). Lambda starts with 5 concurrent pollers and scales up by up to 300 additional instances per minute, to a maximum of 1,000 concurrent batches by default. A newer **provisioned mode** for SQS event source mappings scales 3x faster and supports 16x higher concurrency for high-throughput workloads. If the function returns an error for a batch, Lambda retries the entire batch (by default). Use **Report Batch Item Failures** to allow partial batch success: your function returns a list of specific message IDs that failed, and only those are retried rather than the entire batch.

### SNS: Pub/Sub Fan-Out

SNS (Simple Notification Service) is a publish/subscribe message broker. A producer publishes to a **topic**; SNS delivers a copy of the message to every **subscription**. Subscriptions can be Lambda functions, SQS queues, HTTP endpoints, email addresses, SMS numbers, or mobile push endpoints. The key property: **all subscribers receive the message nearly simultaneously**, which makes SNS the right tool when one event needs to trigger multiple independent workflows.

SNS does not store messages for later retrieval. If a subscriber is unavailable when the message is published, the message is gone (unless you've put an SQS queue behind the SNS subscription, which is the standard fan-out pattern: SNS topic → multiple SQS queues, each with their own consumer). SNS has no concept of at-least-once with retry in the queue sense — for durable delivery, you fan out to SQS.

### EventBridge: Content-Based Routing

EventBridge is an event bus with routing rules. Events are JSON documents. You write **rules** that match events based on their content (field values, prefixes, numeric ranges, `exists` / `not-exists` checks) and route matching events to **targets** — Lambda functions, SQS queues, SNS topics, Step Functions state machines, other event buses, API destinations (external HTTPS endpoints), and more.

The default event bus receives events from AWS services automatically: EC2 state changes, S3 object creation, CodePipeline state changes, etc. You create **custom event buses** for your own application events. EventBridge also supports a **Schema Registry** that can auto-discover event schemas from the bus traffic, generate code bindings, and enforce schema contracts between teams.

EventBridge vs. SNS vs. SQS — the mental model:
- **SQS**: durable queue; one consumer processes each message; used for load-leveling, async work, and retry/DLQ patterns.
- **SNS**: dumb broadcast; multiple subscribers get the same message simultaneously; used for fan-out where you need real-time multi-consumer delivery.
- **EventBridge**: smart router; content-aware rules; used when the event schema determines *which* downstream service handles it, or when you want to decouple the routing logic from the producer entirely. EventBridge also integrates natively with third-party SaaS event sources (Datadog, PagerDuty, Segment, etc.) and supports scheduled rules (replacing CloudWatch Events, which it absorbed).

```mermaid
flowchart TD
    A[New event to dispatch] --> B{Does routing depend<br/>on event content?}
    B -->|Yes| C[EventBridge<br/>content-based rules]
    B -->|No| D{Do multiple consumers<br/>need it simultaneously?}
    D -->|Yes| E[SNS<br/>broadcast fan-out]
    D -->|No| F[SQS<br/>single-consumer durable queue]
```

**Pick EventBridge when routing depends on content, SNS when many consumers need the same event at once, and SQS when one consumer needs durable, load-leveled delivery.**

### API Gateway: The HTTP Front Door

API Gateway is AWS's managed API proxy service. It accepts HTTP requests, applies authentication (IAM sigv4, Cognito JWT, Lambda authorizers), validates request shapes, and routes calls to backends — Lambda, HTTP endpoints, other AWS services directly. For the serverless pattern, the typical configuration is a **Lambda proxy integration** (aws_proxy), where API Gateway forwards the entire request as a structured event to a Lambda function and returns whatever the Lambda returns as the HTTP response.

The important constraint for this lesson: API Gateway's lambda-proxy integration is synchronous by default. The client waits for Lambda to return a response, with a maximum integration timeout of 29 seconds. This is fine for your producer Lambda (which just validates the request and drops a message on SQS — a fast operation), but you cannot have API Gateway wait while a slow consumer does background work. The async decoupling is architectural: the producer Lambda returns quickly after writing to SQS, and the consumer Lambda runs independently.

### Idempotency: The Non-Optional Requirement

SQS standard queues guarantee **at-least-once** delivery. This is not "mostly once." Under normal operation you will see exactly-once delivery; under certain server-side conditions (a storage node coming back online after a brief outage), you will receive the same message twice. This is not a bug; it is the documented contract.

Your consumer Lambda must be **idempotent**: running it twice with the same message produces the same final state as running it once. Approaches:
- Track processed message IDs in a DynamoDB table with a conditional write (only proceed if the ID doesn't already exist). AWS's **Lambda Powertools Idempotency** utility automates this pattern using DynamoDB.
- Use database upsert semantics rather than inserts where the record already existing is not an error.
- Ensure the operation is naturally idempotent (setting a field to a specific value is idempotent; incrementing a counter is not).

FIFO queues with `MessageDeduplicationId` give you exactly-once delivery within the 5-minute deduplication window, which eliminates the need for application-level deduplication — but only within that window and only for exact-ID duplicates. FIFO is not a substitute for idempotent application logic if messages can arrive with different IDs representing the same logical operation.

---

## The Workflow (Copy This)

This walk-through builds the complete pipeline in the AWS console, step by step. You will create: two Lambda functions (producer and consumer), one standard SQS queue, one dead-letter queue, and an API Gateway HTTP API in front of the producer.

**Prerequisites**: an AWS account, a user or role with IAM write access and permission to create Lambda functions, SQS queues, and API Gateway resources. Do this in a non-production account.

### Step 1 — Create the Dead-Letter Queue

1. Open the SQS console. Click **Create queue**.
2. Type: **Standard**. Name: `orders-dlq`.
3. Leave all defaults. Click **Create queue**.
4. Copy the ARN from the queue details page. You will need it in Step 2.

### Step 2 — Create the Main Processing Queue

1. In the SQS console, click **Create queue** again.
2. Type: **Standard**. Name: `orders-queue`.
3. **Visibility timeout**: set to `60` seconds (we will simulate slow processing).
4. Scroll to **Dead-letter queue**. Enable it. Paste the ARN of `orders-dlq`. Set `Maximum receives` to `3`.
5. Click **Create queue**. Copy this queue's URL — you will pass it to the producer Lambda as an environment variable.

### Step 3 — Create the Consumer Lambda (First — so you have something to trigger)

1. Open the Lambda console. Click **Create function**. Author from scratch.
2. Name: `orders-consumer`. Runtime: Python 3.12 (or Node.js 22 — adjust the code below accordingly). Architecture: x86_64.
3. Under **Permissions**, click **Change default execution role → Create a new role with basic Lambda permissions**. Name it `orders-consumer-role`. You will modify this role in a moment.
4. Click **Create function**.
5. In the **Code** tab, replace the default code with:

```python
import json
import random

def lambda_handler(event, context):
    for record in event['Records']:
        body = json.loads(record['body'])
        print(f"Processing order: {body}")

        # Simulate a 30% failure rate to demonstrate DLQ behavior
        if random.random() < 0.3:
            raise Exception(f"Simulated processing failure for order {body.get('order_id')}")

    return {"status": "ok"}
```

6. Click **Deploy**.
7. Under **Configuration → Permissions**, click the role link to open IAM. Add an inline policy granting `sqs:ReceiveMessage`, `sqs:DeleteMessage`, and `sqs:GetQueueAttributes` on the `orders-queue` ARN. (You will add the SQS trigger next, which also needs this.)

### Step 4 — Add the SQS Trigger to the Consumer Lambda

1. In the consumer Lambda's **Function overview**, click **Add trigger**.
2. Select **SQS**. Choose `orders-queue`.
3. Batch size: `1` (for this exercise, so failures are per-message and clear).
4. Leave **Report batch item failures** unchecked for now (you'll see full-batch retry behavior).
5. Click **Add**.

### Step 5 — Create the Producer Lambda

1. Back in Lambda, click **Create function**. Author from scratch.
2. Name: `orders-producer`. Runtime: Python 3.12.
3. Create a new execution role named `orders-producer-role`. You will attach SQS write access next.
4. Click **Create function**.
5. Under **Configuration → Environment variables**, add:
   - Key: `QUEUE_URL`, Value: the URL of `orders-queue` from Step 2.
6. Under **Configuration → Permissions**, click the role → add an inline policy granting `sqs:SendMessage` on the `orders-queue` ARN.
7. In the **Code** tab, replace the default code with:

```python
import json
import boto3
import os
import uuid

sqs = boto3.client('sqs')
QUEUE_URL = os.environ['QUEUE_URL']

def lambda_handler(event, context):
    body = json.loads(event.get('body', '{}'))
    order_id = body.get('order_id', str(uuid.uuid4()))

    response = sqs.send_message(
        QueueUrl=QUEUE_URL,
        MessageBody=json.dumps({
            'order_id': order_id,
            'payload': body
        })
    )

    return {
        'statusCode': 202,
        'body': json.dumps({
            'accepted': True,
            'order_id': order_id,
            'message_id': response['MessageId']
        })
    }
```

8. Click **Deploy**.

### Step 6 — Wire Up API Gateway

1. Open the **API Gateway** console. Click **Create API**.
2. Select **HTTP API** (simpler, lower-latency, and cheaper than REST API for Lambda proxy use). Click **Build**.
3. Under **Integrations**, click **Add integration**. Choose Lambda. Select `orders-producer`. Leave the default payload format version (2.0).
4. For routes, create `POST /orders`.
5. Click through to create. Note the **Invoke URL** on the API overview page.

### Step 7 — Test the Happy Path

Use curl or any HTTP client:

```bash
curl -X POST https://<your-api-id>.execute-api.<region>.amazonaws.com/orders \
  -H "Content-Type: application/json" \
  -d '{"order_id": "test-001", "item": "widget", "qty": 3}'
```

You should receive a 202 response immediately:
```json
{"accepted": true, "order_id": "test-001", "message_id": "<uuid>"}
```

In CloudWatch Logs for `orders-consumer`, within a few seconds you should see the processing log line. The consumer's success or failure is invisible to the API caller — that's the point.

### Step 8 — Prove the DLQ Behavior

The consumer has a 30% random failure rate. Send 20–30 messages and then watch:

```bash
for i in $(seq 1 25); do
  curl -s -X POST https://<your-api-id>.execute-api.<region>.amazonaws.com/orders \
    -H "Content-Type: application/json" \
    -d "{\"order_id\": \"order-$i\"}" > /dev/null
  sleep 0.5
done
```

After a few minutes:
1. Open the `orders-queue` SQS console. Note **Messages in flight** (being retried) and **Messages available** (waiting for a poller).
2. After ~3 receive attempts per message, some messages should appear in `orders-dlq`. Open that queue and click **Send and receive messages → Poll for messages** to see the failed messages in the DLQ.
3. Open CloudWatch Logs for `orders-consumer`. You'll see the `Simulated processing failure` errors and Lambda retrying.

This is the core demonstration: the producer API call never errored. The API returned 202 for every request. Processing failures are fully isolated to the consumer + queue layer.

---

## Produce the Artifact

By the end of this exercise, you should be able to show:

1. **The pipeline exists**: API Gateway invoke URL → `orders-producer` Lambda → `orders-queue` SQS → `orders-consumer` Lambda → `orders-dlq` on repeated failures.

2. **The async contract holds**: the API always returns 202 even while the consumer is failing. Screenshot or capture the curl output showing 202 responses alongside CloudWatch consumer logs showing exceptions.

3. **The DLQ captures poison messages**: after running the batch of 25+ requests, the `orders-dlq` contains messages. Screenshot the SQS console showing messages in the DLQ.

4. **Queue backup under simulated downstream failure**: disable the consumer Lambda's SQS trigger (in the Lambda console, toggle the trigger to disabled). Send another 10 messages via the API. Check `orders-queue` — the `Messages available` count climbs. Re-enable the trigger; the consumer drains the backlog. The API caller was never affected.

A clean artifact includes a screenshot or CLI output of each of those four points, plus the IAM role policies for both Lambda functions (showing least-privilege SQS access).

---

## Pitfalls

### Visibility Timeout Too Short

**Symptom**: the same message is processed multiple times by concurrent consumers, or a single consumer processes a message, crashes before deleting it, and the message is redelivered — causing duplicate side-effects.

**Fix**: set visibility timeout to at least 6x your typical processing time. If your consumer Lambda times out at 30 seconds, set visibility timeout to at least 180 seconds. For the Lambda event source mapping specifically, Lambda sets the visibility timeout to 6x the function timeout automatically — but only if you haven't set a visibility timeout manually that's shorter. If you've manually set a short timeout, Lambda's auto-adjustment won't go below it.

### Lambda Function Timeout Shorter Than Batch Processing Time

**Symptom**: Lambda times out processing a batch, the batch goes back to the queue, all messages in the batch are redelivered, and you see the same records processed over and over.

**Fix**: if you use batch sizes greater than 1, your Lambda timeout must be long enough to process a full batch in the worst case. Size your timeout conservatively. Consider reducing batch size if individual message processing time is variable.

### Not Handling Partial Batch Failures

**Symptom**: one message in a batch of 10 fails; Lambda throws an exception; all 10 messages are retried; the 9 that succeeded are now processed twice.

**Fix**: enable **Report Batch Item Failures** on the SQS trigger. Change your handler to catch per-record exceptions and return a `batchItemFailures` list containing only the message IDs that actually failed. The 9 successful messages are deleted from the queue; only the 1 failure is retried.

```python
def lambda_handler(event, context):
    failures = []
    for record in event['Records']:
        try:
            process(record)
        except Exception as e:
            failures.append({"itemIdentifier": record['messageId']})
    return {"batchItemFailures": failures}
```

### Forgetting the Consumer Lambda Needs SQS Permissions in Its Execution Role

**Symptom**: the SQS trigger is configured, but Lambda logs show `AccessDenied` and no messages are consumed. The SQS console shows messages backed up.

**Fix**: the consumer's execution role needs `sqs:ReceiveMessage`, `sqs:DeleteMessage`, and `sqs:GetQueueAttributes` on the source queue ARN. The Lambda console's "Add trigger" wizard creates the trigger configuration but does not modify the execution role's permissions — you must add the IAM policy yourself.

### Using `raise` / Throwing Exceptions for Expected No-Ops

**Symptom**: messages that are legitimately "no action needed" (e.g., an event that's a duplicate you've already processed) throw an exception, causing retries and eventually ending up in the DLQ.

**Fix**: distinguish between transient failures (worth retrying: database unreachable, downstream API 503) and permanent failures (not worth retrying: duplicate detected, malformed message you cannot parse). For permanent failures, log the issue and return successfully so the message is deleted from the queue. Reserve exceptions for retry-worthy failures. For malformed messages you cannot parse, returning successfully is correct — the DLQ is for messages that fail processing repeatedly, not messages that are definitively invalid and should be discarded.

### Concurrency Limit Exhaustion During Bursts

**Symptom**: a traffic spike causes the consumer Lambda to saturate your account's 1,000-concurrent-execution limit, throttling other functions in the same region. Messages back up in the queue.

**Fix**: set a **reserved concurrency** on your consumer Lambda to isolate its ceiling. This protects other functions from being starved, and it makes the trade-off explicit: the queue backs up (which is fine — it's durable) rather than other functions being throttled (which may not be acceptable). Set the reserved concurrency to the maximum you want the consumer to use, not the maximum you expect it to need during normal operation.

### Producer Lambda Timing Out Waiting for SQS `send_message`

**Symptom**: occasionally the API returns a 504 or the Lambda logs show a timeout error on `sqs.send_message`.

**Fix**: SQS `send_message` is a fast API call (single-digit milliseconds in the same region under normal conditions). If it's timing out, check for VPC misconfiguration: a Lambda in a VPC without a VPC endpoint for SQS will route SQS calls through the internet. Add an SQS VPC interface endpoint, or ensure your Lambda has a route to the public endpoint via a NAT Gateway. Also verify the Lambda's execution role has `sqs:SendMessage`.

### SNS Fan-Out Without a Queue Behind Each Subscriber

**Symptom**: a downstream Lambda subscribed directly to SNS fails; the message is lost. SNS retries a small number of times with backoff and then gives up.

**Fix**: for durable fan-out, subscribe SQS queues to the SNS topic, not Lambda functions directly. Then each SQS queue has a Lambda consumer with proper visibility timeout, retry, and DLQ behavior. This is the standard **SNS → SQS → Lambda** fan-out pattern.

---

## Terms Used

- **Lambda execution environment**: the isolated micro-VM that runs a single concurrent invocation of a Lambda function; initialized on cold start, reused on warm invocations.
- **Cold start**: the latency added when Lambda must initialize a new execution environment before running your handler; includes downloading code, starting the runtime, and running initialization code outside the handler.
- **Warm invocation**: a Lambda invocation that reuses an already-initialized execution environment; no cold start penalty.
- **Provisioned concurrency**: a Lambda feature that pre-initializes a fixed number of execution environments, eliminating cold starts for those instances; incurs an hourly cost independent of invocations.
- **Reserved concurrency**: a per-function ceiling on simultaneous executions; prevents a function from starving others but also prevents it from scaling past the limit.
- **Synchronous invocation**: a Lambda invocation mode where the caller waits for the function to return; used by API Gateway and direct `RequestResponse` calls.
- **Asynchronous invocation**: a Lambda invocation mode where Lambda queues the event internally and immediately returns 202 to the caller; the function runs in the background.
- **Event source mapping**: a Lambda resource that polls a source (SQS, Kinesis, DynamoDB Streams) and invokes the function with batches of records.
- **SQS (Simple Queue Service)**: AWS's managed message queue; producers write messages, consumers read and delete them; guarantees at-least-once delivery on standard queues.
- **Visibility timeout**: the period during which SQS hides a received message from other consumers, giving the receiver time to process and delete it; if not deleted before expiry, the message becomes visible again for redelivery.
- **Dead-letter queue (DLQ)**: a separate SQS queue that receives messages that have exceeded the `maxReceiveCount` on the source queue; used for diagnosing and handling poison messages.
- **maxReceiveCount**: the number of times SQS will deliver a message before moving it to the DLQ; configurable per queue.
- **Batch item failure reporting**: a Lambda SQS trigger feature where the function returns the specific message IDs that failed, allowing only those messages to be retried rather than the entire batch.
- **At-least-once delivery**: the delivery guarantee of standard SQS queues — every message is delivered one or more times; the "or more" requires consumers to be idempotent.
- **Idempotency**: the property of an operation that produces the same result whether run once or many times; required for any consumer of an at-least-once delivery system.
- **SNS (Simple Notification Service)**: a pub/sub messaging service where a message published to a topic is delivered to all subscribers simultaneously; no durability/retry on the subscriber side without a backing SQS queue.
- **SNS topic**: the named channel to which producers publish; subscribers register against a topic.
- **SNS subscription**: a registered delivery endpoint for a topic (SQS queue, Lambda function, email, SMS, HTTP endpoint).
- **Fan-out pattern**: the architecture of publishing once to SNS and having multiple SQS queues (each with a Lambda consumer) receive a copy independently and durably.
- **EventBridge**: AWS's event bus service; routes JSON events to targets based on content-matching rules; integrates with AWS services, custom applications, and third-party SaaS providers.
- **EventBridge rule**: a matching expression evaluated against incoming events; events that match are forwarded to one or more targets.
- **EventBridge Schema Registry**: a component that auto-discovers and stores schemas for events flowing through an event bus; can generate code bindings for producers and consumers.
- **API Gateway HTTP API**: a lightweight, low-latency API proxy; cheaper and faster than REST API for Lambda proxy use cases; maximum integration timeout of 29 seconds.
- **Lambda proxy integration (aws_proxy)**: an API Gateway integration type that forwards the entire HTTP request as a structured Lambda event and returns the Lambda function's return value as the HTTP response.
- **Load leveling**: the architectural benefit of a queue between producer and consumer: traffic bursts fill the queue, and the consumer processes at a steady rate rather than being overwhelmed.
- **Blast radius reduction**: the benefit of decoupling where a consumer failure affects only the queue backlog, not the producer's availability or the caller's experience.
- **FIFO queue**: an SQS queue variant that delivers messages in strict order within a message group and exactly-once within a 5-minute deduplication window; lower throughput and higher cost than standard queues.
- **MessageDeduplicationId**: an ID attached to an SQS FIFO message used to detect and discard duplicates within the deduplication window.

---

## Going Deeper

**On Lambda internals**: The AWS Lambda team has published detailed documentation on the execution environment lifecycle, including the init, invoke, and shutdown phases. The distinction between *init duration* (billed) and *restore duration* (for SnapStart) is worth understanding if you operate Java workloads. Search the AWS Lambda developer guide for "execution environment."

**On SQS patterns**: The AWS re:Invent talk "Building event-driven architectures on AWS" (available on YouTube) covers the SQS/SNS/EventBridge decision matrix in depth. The AWS Builder Center has a dedicated guide on resilient queue design with DLQs.

**On idempotency**: The AWS Lambda Powertools library (available for Python, Java, TypeScript, and .NET) provides a production-ready idempotency decorator backed by DynamoDB. Using it correctly takes about 20 lines of configuration. This is the fastest path from "theoretically idempotent" to "provably idempotent."

**On EventBridge vs. SQS/SNS**: EventBridge's schema registry and third-party SaaS integrations make it the default choice for new event-driven architectures at many organizations, but SQS remains the right tool whenever durable queueing and backpressure are the primary concerns. The two are complementary: EventBridge for routing and SNS for fan-out, both feeding SQS for durable consumption.

**On Step Functions**: for workflows that exceed Lambda's 15-minute execution limit, or that require complex branching, parallel execution, and human approval steps, AWS Step Functions is the natural successor. Step Functions can call Lambda, SQS, SNS, and EventBridge as integrated actions. The Express Workflow variant runs at higher throughput for short-lived workflows; Standard Workflows provide durable execution history for long-running orchestrations.

**The bridge to rung 6**: You now have a pipeline that accepts and processes work asynchronously. Rung 6 asks: what happens when that pipeline is serving real users at scale — and what happens when an Availability Zone goes down? Load balancers and Auto Scaling Groups are the elastic, self-healing capacity layer that sits in front of (and around) the services you have just learned to decouple. The techniques there build directly on your understanding of how a queue absorbs spikes: an ASG does for compute what SQS does for messages — it smooths and absorbs, so individual component failure doesn't cascade to total system failure.
