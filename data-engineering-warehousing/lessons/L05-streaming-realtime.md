# L05 — Streaming & Real-Time Pipelines (incl. Time-Series Aggregation)

> **When batch latency is too slow**: streaming processes events continuously, enabling sub-minute aggregations — but it introduces complexity that batch sidesteps, so the first question is always "do you actually need this?"

**Tier:** Intermediate · **Lesson handle:** Design a streaming pipeline that produces per-panel completion counts in 5-minute windows; handle late-arriving events and describe exactly-once delivery.

---

## Intuition

Imagine you're running a panel study where 2,000 respondents are completing a 15-minute survey simultaneously during a 4-hour window. The client is watching a live dashboard. The project manager needs to know at 2:15 PM whether the completion rate for the 18–34 age bracket is on track to hit quota by 4 PM — so they can decide whether to send a booster invite. The nightly batch pipeline delivers data by 6 AM the next morning. The hourly batch pipeline is an hour stale. Even a 5-minute batch is too slow for a real-time launch decision.

This is the genuine use case for streaming. Not because streaming is architecturally superior, but because the business question requires sub-minute freshness. The streaming pipeline processes each completion event the moment it is emitted, updates a running aggregate, and surfaces it to the dashboard in seconds.

---

## What's Actually Happening

### The streaming architecture

A streaming pipeline has four components:

```
Producers          Message Queue       Stream Processor    Sink
┌───────────┐       ┌─────────┐       ┌─────────┐     ┌─────────┐
│ Survey API    │ ─→│ Kafka /   │ ─→│ Flink /   │ ─→│ BigQuery /│
│ (completion   │   │ Kinesis / │   │ Spark /   │   │ Redis     │
│  event fired) │   │ Pub/Sub   │   │ Dataflow  │   │ Dashboard │
└───────────┘       └─────────┘       └─────────┘     └─────────┘
```

**Producers**: Application services that emit events when something happens. The survey API emits a `completion_event` JSON payload when a respondent submits.

**Message queue** (Kafka, Kinesis, Pub/Sub): A durable, ordered log of events. Producers write events to the queue; consumers read from it. The queue decouples producers from consumers — if the stream processor is slow, events wait in the queue rather than blocking the API. Events are typically retained for 7–30 days.

**Stream processor** (Flink, Spark Structured Streaming, Kafka Streams, Dataflow): Reads events from the queue continuously, applies transformations and windowed aggregations, and writes results to a sink. This is where most of the complexity lives.

**Sink**: Where results are written. Options: a BigQuery table (for near-real-time analytics), a Redis cache (for sub-second dashboard reads), a Postgres table (for operational queries), or another Kafka topic (for downstream consumers).

### Event time vs. processing time

This is the most important concept to get right in streaming:

**Event time**: when the event actually happened in the real world. A survey completion at 14:23:07 UTC has event time 14:23:07.

**Processing time**: when the system received and processed the event. If the survey API is slow, the event might not arrive at Kafka until 14:23:45. If a consumer was restarting, it might process the event at 14:25:00.

In batch processing, you always query by event time ("completions on 2024-01-15") and the batch job runs after all events for that day have arrived. In streaming, the processor sees events in processing time order, which may differ from event time order if events arrive out of order or late.

**Why it matters**: if you compute "completions in the 14:20–14:25 window" using processing time, late-arriving events that were emitted at 14:22 but arrived at 14:27 are placed in the wrong window. If you use event time, they belong in the right window — but you need a strategy for deciding when the window is "done enough" to emit results.

### Watermarks

A **watermark** is the stream processor's estimate of how far behind real time the event stream is. If the watermark is at 14:20:00, it means: "I have seen events up to 14:20:00 event time, and I believe any event with event time before 14:20:00 has already arrived (or is considered too late)." When the watermark advances past the end of a window, that window is closed and its result is emitted.

**Watermark lag** is the time between the current event time and the watermark. A lag of 30 seconds means: "I'll wait up to 30 seconds for late arrivals before closing a window." This is the latency vs. completeness trade-off:
- **Smaller lag** (e.g., 5s): lower latency, more late events missed
- **Larger lag** (e.g., 5 min): higher latency, fewer late events missed

For a real-time panel dashboard where survey completions happen through a web form, the event-to-Kafka lag is usually under 5 seconds. A watermark lag of 30–60 seconds is usually sufficient.

### Windowed aggregations

**Tumbling windows**: Fixed-size, non-overlapping. "Completions per 5-minute window."
- Window 0: [14:00, 14:05)
- Window 1: [14:05, 14:10)
- Window 2: [14:10, 14:15)

Each event belongs to exactly one window. Simple, easy to understand, used for dashboards and regular reporting.

**Hopping windows**: Fixed size with a shorter advance interval. "5-minute windows, advancing every 1 minute."
- Window 0: [14:00, 14:05)
- Window 1: [14:01, 14:06)
- Window 2: [14:02, 14:07)

Each event may belong to multiple windows. Used for rolling averages.

**Session windows**: Opened by an event, closed after a gap of inactivity. "Group survey interactions separated by less than 30 minutes into one session." Useful for user journey analysis.

For panel completion monitoring: tumbling 5-minute windows are the standard.

### Exactly-once semantics

Streaming guarantees fall into three categories:

**At-most-once**: An event is processed 0 or 1 times. The processor never retries. An event may be lost if the processor crashes. Fastest, least correct.

**At-least-once**: An event is processed 1 or more times. Retries on failure. Events may be counted multiple times (duplicates). Common default.

**Exactly-once**: An event is processed exactly once, even across processor restarts and failures. Requires coordination between the queue, processor, and sink. Most correct, most complex.

For panel completion counts, duplicates are harmful (the count is inflated). Achieving exactly-once requires:
1. **Idempotent sinks**: the sink can receive the same event twice without double-counting (e.g., UPSERT by event ID rather than INSERT)
2. **Transactional commits**: the processor commits its offset to the queue atomically with writing to the sink
3. **Deduplication layer**: if the sink doesn't support idempotent writes, add an explicit deduplication step (check the event ID before counting)

For a founding engineer context: at-least-once delivery + idempotent sink (UPSERT by completion_id) achieves the same practical result as exactly-once without the infrastructure complexity.

### Time-series aggregation for dial-curve monitoring

A common research company use case: monitoring a survey launch in real time as the dial-curve fills. The dial curve shows completion count vs. time; the goal is to see whether the panel is completing at the expected rate.

Streaming pipeline output schema for this:
```sql
CREATE TABLE streaming.panel_completions_5m (
    window_start     TIMESTAMP NOT NULL,
    window_end       TIMESTAMP NOT NULL,
    panel_id         BIGINT NOT NULL,
    segment_code     VARCHAR(50),     -- demographic segment
    completions      INTEGER NOT NULL DEFAULT 0,
    qualifiers       INTEGER NOT NULL DEFAULT 0,  -- passed all screeners
    _computed_at     TIMESTAMP NOT NULL,
    PRIMARY KEY (window_start, panel_id, segment_code)
);
```

The dashboard query:
```sql
SELECT
    window_start,
    SUM(completions) AS total_completions,
    SUM(qualifiers) AS total_qualifiers,
    ROUND(100.0 * SUM(qualifiers) / NULLIF(SUM(completions), 0), 1) AS qualification_rate
FROM streaming.panel_completions_5m
WHERE panel_id = 12345
  AND window_start >= NOW() - INTERVAL '4 hours'
GROUP BY window_start
ORDER BY window_start;
```

This produces a time series the dashboard can plot as a dial curve, updated every 5 minutes.

### When NOT to use streaming

Streaming is genuinely harder than batch. Before reaching for it:

- **Is hourly batch actually too slow?** For most client reports, a 6 AM daily refresh is sufficient. For most operational dashboards, hourly is fine.
- **Can you fake it with micro-batch?** Run the batch pipeline every 5 minutes. Airflow supports this. Much simpler than a real streaming pipeline, and gets you to 5-minute latency.
- **Does the business need will sustain the operational burden?** Streaming pipelines require more operational expertise, more monitoring, and more complex failure handling than batch pipelines.

The right answer is almost always: start with batch, go to micro-batch if needed, go to true streaming only when micro-batch is genuinely insufficient.

---

## The Workflow

**Step 1: Define the event schema.**

What does the completion event look like when it leaves the application?
```json
{
  "event_id": "uuid-...",
  "event_type": "survey_completion",
  "event_time": "2024-01-15T14:23:07Z",
  "respondent_id": 98765,
  "survey_id": 4321,
  "panel_id": 12345,
  "segment_code": "F_25_34",
  "qualified": true,
  "duration_seconds": 847
}
```

**Step 2: Publish to the message queue.**

The API service publishes the event to a Kafka topic (`survey.completions`) immediately after writing to Postgres. This is an outbox pattern: write to Postgres + publish to Kafka in the same application transaction to avoid losing events.

**Step 3: Define the streaming job.**

```python
# Pseudocode (Flink Python API or PySpark Structured Streaming)
stream = kafka.read_stream('survey.completions')
    .parse_json(schema)
    .assign_event_time('event_time')
    .set_watermark('event_time', delay=timedelta(seconds=30))

aggregated = stream
    .window(TumblingEventTimeWindows.of(minutes(5)))
    .group_by(['panel_id', 'segment_code'])
    .agg(
        count('*').alias('completions'),
        count_if('qualified').alias('qualifiers')
    )

aggregated.write_stream(sink='bigquery.panel_completions_5m', mode='upsert')
```

**Step 4: Handle late arrivals.**

With a 30-second watermark, events more than 30 seconds late after window close are dropped. For a 5-minute window, this means events emitted at 14:23:07 but not received until after 14:05:30 (the window closes, watermark advances) are counted in the wrong window or dropped. Accept this as the latency/completeness trade-off — 30-second late arrival tolerance is fine for a launch dashboard.

```mermaid
sequenceDiagram
    participant P as Survey API
    participant K as Kafka topic
    participant F as Stream Processor
    participant S as Sink

    P->>K: publish completion, event time 14:23:00
    Note over F: Window [14:20, 14:25) still open
    F->>F: watermark advances to 14:24:50
    F->>S: close window, emit [14:20, 14:25) result
    Note over F: watermark now past 14:25:00
    P->>K: publish completion, event time 14:23:00, late arrival
    F->>F: event time is before the watermark, mark as late
    F-->>S: late event dropped, not added to any window
```
*A late event that arrived after its own window's watermark closed the window — the trade-off streaming makes for low latency.*

**Step 5: Monitor the pipeline.**

Key metrics to track:
- Consumer lag: how far behind is the processor reading from Kafka?
- Watermark lag: how far behind real time is the watermark?
- Late event rate: what fraction of events are arriving after their window closes?
- Output freshness: when was the most recent row written to the sink?

---

## Produce the Artifact

Design a streaming pipeline for panel completion monitoring:

1. **Event schema**: write the JSON schema for the completion event (at least 8 fields)
2. **Kafka topic design**: topic name, number of partitions (and why), key column (for ordered delivery within a panel)
3. **Streaming job pseudocode**: window type, window size, watermark lag, aggregation, sink
4. **Output table DDL**: the table the streaming job writes to, with PK and partitioning
5. **Late arrival handling**: an event with event_time 14:23:00 arrives at processing time 14:28:45. The window [14:20, 14:25) has closed with watermark lag 30s. What happens to this event? Is this acceptable for the launch dashboard use case? Why or why not?
6. **Micro-batch alternative**: how would you achieve 5-minute freshness using Airflow + a batch pipeline instead of a streaming pipeline? What are the trade-offs?

---

## Pitfalls

**Pitfall 1: Using processing time instead of event time for window boundaries.**

This produces windows that depend on when the processor was running, not when events occurred. If the processor restarts and catches up on a backlog, it bins events from 2 PM into the "4 PM window" because that's when they were processed. Event time is almost always what you want.

---

**Pitfall 2: Setting the watermark too tight.**

A 0-second watermark means any event arriving even 1 second late is dropped. Mobile survey completions may be queued locally on the device and batch-uploaded when connectivity is restored — sometimes minutes or hours late. Tune the watermark lag to your actual event delivery distribution, not to a theoretical minimum.

---

**Pitfall 3: No idempotent sink.**

At-least-once delivery means events are sometimes processed twice. If your sink does `INSERT INTO counts VALUES (panel_id, window_start, count + 1)`, a retry produces an incorrect count. Use UPSERT with a unique key (window_start, panel_id, segment_code) and an absolute count recomputed from all events in the window, not an incremental one.

---

**Pitfall 4: Building streaming before batch is stable.**

Streaming pipelines are harder to debug, harder to backfill (if the processor crashed and missed 10 minutes of events, you need a separate backfill mechanism), and harder to monitor. If the batch pipeline isn't reliable yet, streaming will compound the problems. Batch first, then streaming.

---

**Pitfall 5: Kafka partition count too low.**

Kafka consumers parallelize by partition. If you have 1 partition and need 5 consumers for throughput, you're bottlenecked on the partition. Set partition count to the maximum number of parallel consumers you'll ever need (typically 12–48 for an analytics stream). You can't reduce partitions without recreating the topic.

---

## Terms Used

- **Event time**: When the event occurred in the real world, recorded in the event payload.
- **Processing time**: When the streaming system received and processed the event.
- **Watermark**: The processor's estimate of the minimum event time in future arrivals; used to decide when to close a window.
- **Tumbling window**: Fixed-size, non-overlapping time window for aggregation.
- **Hopping window**: Fixed-size window with a shorter advance interval; events can belong to multiple windows.
- **Session window**: Bounded by inactivity gaps rather than fixed time intervals.
- **At-least-once**: Delivery guarantee that events are processed at least once; duplicates possible.
- **Exactly-once**: Delivery guarantee that each event is processed exactly once; requires coordination between queue, processor, and sink.
- **Consumer lag**: How many messages the consumer is behind the latest message in the Kafka topic.
- **Micro-batch**: Running a batch pipeline on a very short interval (1–10 minutes) to approximate streaming latency with batch simplicity.

---

## Going Deeper

**Read:** The Flink documentation section on "Event Time and Watermarks" — the clearest explanation of event time vs. processing time with diagrams.

**Read:** Kafka's documentation on consumer groups and partition assignment — understanding this is required for diagnosing consumer lag.

**Practice:** Build a micro-batch pipeline (Airflow DAG running every 5 minutes) that mimics streaming for panel completion counts. Compare the operational complexity to a real streaming pipeline.

**Bridge to L06 — Data Quality, Validation & Testing:**

Both batch and streaming pipelines can fail silently. A streaming job that drops late events, a batch pipeline that has an off-by-one in its watermark, a schema change that causes NULLs to propagate silently — all of these corrupt your warehouse data without throwing an error. L06 covers how to make pipelines responsible for the quality of the data they produce: assertions, tests, and quality dashboards that catch problems before they reach clients.
