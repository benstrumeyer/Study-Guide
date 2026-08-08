# L04 — Message Ordering and Delivery Semantics Under Test

## Intuition

Imagine a mail carrier who is honest about the job but not heroic about it. Most days your mail arrives once, in the order it was sent. Some days a letter arrives twice because the carrier wasn't sure you got it the first time. Some days Tuesday's bill shows up after Wednesday's magazine because it got stuck in a different sorting bin. Some days a letter is lost outright, and it only reappears a week later after you call and ask them to check again.

You don't fix this by yelling at the postal service until it promises perfect delivery — it can't, not economically, not at scale. You fix it by building an inbox process that produces the correct filed-paperwork state no matter which of those things happens: you check the postmark before you act on a letter, you keep a log of letters you've already filed so you don't file the same one twice, and you have a rule for treating a late-arriving letter correctly instead of blindly overwriting what you already know.

Message brokers are the same deal. Kafka, SQS, RabbitMQ, Pub/Sub, NATS — none of them hand your consumer a single, ordered, exactly-once stream in the way people mentally model it. They hand you *some* ordering guarantee, scoped narrowly (usually per-partition or per-key), and *at least* one delivery, with retries that can duplicate and rebalances that can reorder. Your consumer's job is to reach the correct end state regardless. This lesson is about building an "evil mail carrier" you control on command — a fake broker that reorders, duplicates, and drops messages — and using it to prove your consumer's idempotency and ordering handling actually survives contact with reality, instead of just looking clean on the one lucky path your integration test happens to exercise.

## What's actually happening

Three things are true about almost every production message broker, and none of them are edge cases — they are the *normal operating mode* under rebalances, retries, autoscaling, and ordinary network jitter:

1. **Duplication is the default cost of not losing messages.** A broker configured for at-least-once delivery will redeliver a message if it doesn't get an ack in time — including the completely normal case where your consumer processed the message fine but crashed, restarted, or lost the connection a millisecond before committing the offset. The message isn't broken; the ack protocol just can't tell "processed but not acked" apart from "not processed at all," so it re-sends. Consumer-group rebalances also routinely cause a brief window where two consumer instances both think they own a partition and both process the same batch.

2. **Ordering is scoped, not global.** Kafka guarantees order within a partition, not across partitions, and a consumer group rebalance can hand a partition to a different worker mid-stream, so a message with a lower offset can genuinely be *processed* after one with a higher offset if the two land on different workers with different processing latency. SQS standard queues explicitly promise no ordering at all; FIFO queues promise order only within a message group. "The event that logically happened first" and "the message that is handled first" are two different things unless you go out of your way to make them the same thing.

3. **Drops are real, and retries are how you paper over them.** A message can go missing because a producer used a low-durability ack setting (`acks=0`), because a consumer's DLQ policy silently discards after N failed attempts, or because a network partition ate the response even though the write actually landed. The fix is never "make drops impossible" — it's "make redelivery idempotent," which pushes the drop problem into the duplication problem you already have to solve.

The consequence: there is no such thing as "exactly-once delivery" as a broker feature you can just turn on and trust end-to-end (Kafka's transactional producer + idempotent producer combo gets you exactly-once *within* a Kafka-to-Kafka pipeline, under specific conditions — it does not extend to an arbitrary external side effect like a database write or an email send). What you actually build is **effectively-once processing**: at-least-once delivery from the broker, plus an idempotent, order-tolerant consumer, so that duplication and reordering are absorbed before they become duplicate side effects or corrupted state.

| Semantic | What the broker promises | What can still go wrong | What the consumer must do |
|---|---|---|---|
| At-most-once | Deliver 0 or 1 times, never retries | Silent message loss | Nothing recovers a truly-lost message; only useful for non-critical data |
| At-least-once | Deliver 1 or more times | Duplicates, and reordering across retries | Dedup by message id + ignore/handle duplicates safely |
| Effectively-once (built, not bought) | At-least-once + consumer-side guarantees | Nothing, if built correctly | Dedup **and** an ordering guard, tested under fault injection |

This lesson is about proving the third row actually holds, instead of assuming it because the code "looks idempotent."

## The workflow

1. **Pin down what "correct end state" means for your consumer**, independent of delivery order. Usually this is a final field value ("account status is `active`"), not a count of how many times something ran. If the correct end state genuinely depends on order of arrival being preserved exactly (e.g., an append-only audit log), that's a different, stronger requirement than what this lesson covers — say so explicitly rather than silently testing the weaker property.

2. **Build or reuse a fault-injecting fake broker** that can independently dial in reordering, duplication, and drop rates, seeded so every failing run is reproducible. It should not "simulate a broker's API surface" — it should simulate a broker's *failure surface*. A fake that only ever delivers messages once, in order, in a loop, isn't testing delivery semantics; it's testing your happy path with extra steps.

3. **Establish a canonical run first**: fault-free publish and deliver, apply once each, record the resulting state. This is your oracle. Every faulted run's assertion is "state equals the canonical state," not some hand-derived expected value per test — this is the same fixed-point-assertion instinct as convergence testing (L05), scoped to one consumer instead of a replica set.

4. **Write the consumer with two independent defenses**, not one:
   - A **dedup store** keyed by message id, so a re-delivered message is a no-op.
   - An **ordering guard** keyed by a monotonic per-entity sequence (partition offset, or a producer-assigned version number — never wall-clock time), so a message that arrives late doesn't clobber a value that a later message already set.
   
   Either defense alone is insufficient: dedup alone doesn't stop a *different* message for the same key from applying out of order; an ordering guard alone doesn't stop the exact same message from applying twice if it happens to still pass the "newer than what I have" check (e.g., replayed before anything newer has landed).

5. **Run each fault dimension in isolation first** — pure reordering, pure duplication, pure drop-then-retry — so a failure tells you which defense broke. Then run them combined, because production faults compound: a rebalance produces both duplication *and* reordering in the same few seconds.

6. **Model drop-then-retry as two phases**, not a single pass: first delivery (with some messages dropped), then an explicit redrive step that redelivers whatever never showed up. This mirrors how real systems recover drops — DLQ redrive, producer retry-on-timeout, manual replay — and it's the phase where the ordering guard earns its keep, because the redriven message is now stale relative to whatever already landed.

7. **Iterate over many seeds, not one.** A single seed proves one interleaving works. Twenty to fifty seeds per fault profile, run in CI every time (not just once when you wrote the test), is what actually exercises the space — same discipline as the stress/soak habit from L03, applied to delivery order instead of thread interleaving.

8. **On failure, print the seed and the exact delivered sequence.** A delivery-semantics test that fails and gives you no way to replay the exact faulted sequence is worse than not having the test — you'll "fix" it by loosening an assertion instead of fixing the bug.

## Produce the artifact

The artifact below is a self-contained, in-memory fault-injecting broker, an idempotent+order-tolerant consumer, and a pytest suite that proves the consumer converges to the same end state under duplication, reordering, and dropped-then-retried delivery. It's deliberately small enough to read in one sitting — the point is the *shape* of the defenses and the *shape* of the tests, which you port to your real broker client (or wrap around `testcontainers`/`EmbeddedKafka`/LocalStack once the logic is proven here).

`broker.py`:

```python
import random
import uuid
from collections import defaultdict
from dataclasses import dataclass


@dataclass(frozen=True)
class Message:
    key: str
    value: dict
    message_id: str
    offset: int  # monotonic per-key sequence, assigned at publish time


class FaultInjectingBroker:
    """In-memory single-topic broker with independently injectable faults.

    Faults are applied at *delivery* time against the publish log, so the
    log itself always reflects "what really happened," and tests can diff
    a faulted delivery against a fault-free canonical one.
    """

    def __init__(self, seed: int | None = None):
        self._rng = random.Random(seed)
        self._log: list[Message] = []
        self._offsets: dict[str, int] = defaultdict(int)
        self.drop_rate = 0.0       # fraction of messages dropped on first delivery
        self.duplicate_rate = 0.0  # fraction of messages redelivered a second time
        self.reorder_window = 0    # max positions a message can be shifted

    def publish(self, key: str, value: dict) -> Message:
        offset = self._offsets[key]
        self._offsets[key] += 1
        msg = Message(key=key, value=value, message_id=str(uuid.uuid4()), offset=offset)
        self._log.append(msg)
        return msg

    def deliver(self) -> list[Message]:
        """One faulted delivery sequence, deterministic given the seed."""
        sequence = self._reorder(list(self._log))
        sequence = self._duplicate(sequence)
        sequence = self._drop(sequence)
        return sequence

    def redeliver_dropped(self, previously_delivered: list[Message]) -> list[Message]:
        """Simulate a DLQ redrive / producer retry-on-timeout: whatever was
        published but never showed up in a prior delivery, delivered now."""
        seen = {m.message_id for m in previously_delivered}
        return [m for m in self._log if m.message_id not in seen]

    def _reorder(self, sequence: list[Message]) -> list[Message]:
        if self.reorder_window <= 0:
            return sequence
        out = list(sequence)
        for i in range(len(out)):
            j = min(len(out) - 1, i + self._rng.randint(0, self.reorder_window))
            out[i], out[j] = out[j], out[i]
        return out

    def _duplicate(self, sequence: list[Message]) -> list[Message]:
        out = []
        for msg in sequence:
            out.append(msg)
            if self._rng.random() < self.duplicate_rate:
                out.append(msg)  # same message_id — a real redelivery, not a new message
        return out

    def _drop(self, sequence: list[Message]) -> list[Message]:
        return [m for m in sequence if self._rng.random() >= self.drop_rate]
```

`consumer.py`:

```python
from broker import Message


class IdempotentConsumer:
    """Projects messages into a key-value store, safe under duplication
    and out-of-order delivery via two independent defenses."""

    def __init__(self):
        self.state: dict[str, dict] = {}
        self._seen_message_ids: set[str] = set()
        self._applied_offset: dict[str, int] = {}

    def handle(self, msg: Message) -> None:
        # Defense 1: dedup by message id — the exact same delivery, twice.
        if msg.message_id in self._seen_message_ids:
            return
        self._seen_message_ids.add(msg.message_id)

        # Defense 2: ordering guard by per-key monotonic offset — a
        # different, stale message for a key that already moved forward.
        last_offset = self._applied_offset.get(msg.key, -1)
        if msg.offset <= last_offset:
            return

        # NOTE: in a real system, marking-seen and applying state must be
        # one atomic transaction (same DB write). Doing them as two
        # separate operations reintroduces the exact bug this test proves
        # doesn't exist. See Pitfalls.
        self._applied_offset[msg.key] = msg.offset
        self.state[msg.key] = msg.value
```

```mermaid
flowchart TD
    Start["message arrives"] --> Seen{"message_id already seen?"}
    Seen -->|yes| Drop1["drop: duplicate delivery"]
    Seen -->|no| Mark["record message_id as seen"]
    Mark --> Stale{"offset <= last applied offset for key?"}
    Stale -->|yes| Drop2["drop: stale, out of order"]
    Stale -->|no| Apply["apply state change, record offset"]
```

*The two independent defenses inside `IdempotentConsumer.handle()`: dedup by message id, then an ordering guard by per-key offset.*

`test_delivery_semantics.py`:

```python
import pytest
from broker import FaultInjectingBroker
from consumer import IdempotentConsumer

EVENTS = [
    ("user:1", {"status": "created"}),
    ("user:1", {"status": "verified"}),
    ("user:1", {"status": "active"}),
    ("user:2", {"status": "created"}),
    ("user:2", {"status": "active"}),
]


def canonical_state() -> dict:
    """Fault-free delivery: the oracle every faulted run is checked against."""
    broker = FaultInjectingBroker(seed=0)
    for key, value in EVENTS:
        broker.publish(key, value)
    consumer = IdempotentConsumer()
    for msg in broker.deliver():
        consumer.handle(msg)
    return consumer.state


@pytest.fixture
def expected():
    return canonical_state()


@pytest.mark.parametrize("seed", range(20))
def test_out_of_order_delivery_converges(expected, seed):
    broker = FaultInjectingBroker(seed=seed)
    for key, value in EVENTS:
        broker.publish(key, value)
    broker.reorder_window = 3

    consumer = IdempotentConsumer()
    for msg in broker.deliver():
        consumer.handle(msg)

    assert consumer.state == expected, f"seed={seed} failed to converge under reordering"


@pytest.mark.parametrize("seed", range(20))
def test_duplicate_delivery_is_idempotent(expected, seed):
    broker = FaultInjectingBroker(seed=seed)
    for key, value in EVENTS:
        broker.publish(key, value)
    broker.duplicate_rate = 0.4

    consumer = IdempotentConsumer()
    for msg in broker.deliver():
        consumer.handle(msg)

    assert consumer.state == expected, f"seed={seed} produced a side effect from a duplicate"


@pytest.mark.parametrize("seed", range(20))
def test_dropped_then_retried_delivery_recovers(expected, seed):
    broker = FaultInjectingBroker(seed=seed)
    for key, value in EVENTS:
        broker.publish(key, value)
    broker.drop_rate = 0.3

    consumer = IdempotentConsumer()
    first_pass = broker.deliver()
    for msg in first_pass:
        consumer.handle(msg)

    # A DLQ redrive or producer retry sweep, arriving after the fact —
    # this is the phase that actually exercises the ordering guard.
    for msg in broker.redeliver_dropped(first_pass):
        consumer.handle(msg)

    assert consumer.state == expected, f"seed={seed} did not recover from drop+retry"


@pytest.mark.parametrize("seed", range(50))
def test_combined_worst_case_still_converges(expected, seed):
    """Production faults compound — a rebalance produces duplication AND
    reordering in the same few seconds. This is the test that matters most."""
    broker = FaultInjectingBroker(seed=seed)
    for key, value in EVENTS:
        broker.publish(key, value)
    broker.reorder_window = 3
    broker.duplicate_rate = 0.3
    broker.drop_rate = 0.2

    consumer = IdempotentConsumer()
    first_pass = broker.deliver()
    for msg in first_pass:
        consumer.handle(msg)
    for msg in broker.redeliver_dropped(first_pass):
        consumer.handle(msg)

    assert consumer.state == expected, f"seed={seed} diverged under combined faults"
```

Run it: `pytest test_delivery_semantics.py -v`. Every parametrized case that fails prints the seed in its id (`test_combined_worst_case_still_converges[37]`), so a red run in CI is a reproducible bug report, not a "huh, flaky" shrug.

Notice what each test actually proves, mapped back to what must teach here: `FaultInjectingBroker` *is* the fault-injecting-fake-broker; `test_duplicate_delivery_is_idempotent` is the idempotent-consumer-test; `test_out_of_order_delivery_converges` is the out-of-order-delivery-test; and the whole suite together, especially the combined-worst-case test, is what it means to actually verify delivery-semantics rather than assume them from a broker's marketing page.

## Pitfalls

- **Testing the fault injector instead of the consumer.** If your "test" only asserts that `broker.deliver()` sometimes returns messages out of order, you've tested your fake, not your system. The assertion always has to land on consumer end state, checked against the canonical run.
- **Testing faults in isolation and never combined.** Reordering-only and duplication-only tests can both pass while the combined case fails, because the offset guard's `<=` comparison interacts differently when a duplicate arrives *between* two out-of-order originals. Always keep a combined "worst case" test, not just the three clean ones.
- **Confusing broker-level message-id dedup with business-level idempotency.** Message-id dedup only catches the *same* message redelivered. It does nothing for two *different* messages that both mean "charge this customer $10" — e.g., an HTTP client that times out, retries, and the original request actually succeeded, so now two distinct requests with two distinct message ids hit the broker. That needs a business idempotency key (client-supplied dedup token, natural key) checked against a durable dedup table, which is a superset of what this lesson's `message_id` dedup covers — don't let one give false confidence about the other.
- **Using wall-clock time as the ordering guard.** Producer clocks skew, retries can be issued minutes after the original, and "latest timestamp wins" silently reintroduces the exact bug you're testing for. Use a per-key monotonic sequence assigned at publish time (partition offset, producer-side version counter) — never `time.time()`.
- **Splitting "mark as seen" and "apply the state change" into two non-atomic steps.** If a consumer commits "I've seen message X" and then crashes before applying X's effect, the redelivered X is now silently swallowed by your own dedup store — a self-inflicted drop. The seen-set write and the state write must be the same transaction (same DB commit, or an outbox pattern), or the dedup mechanism itself becomes a source of data loss.
- **Choosing an unrealistic reorder window.** A global shuffle across the entire message log doesn't resemble any real broker's failure mode — Kafka's per-partition ordering means skew is bounded to roughly a rebalance window's worth of in-flight messages, not the whole topic history. An unbounded fake reorder window either makes the test impossible to pass for good reason (you're testing a guarantee no real system needs to provide) or gives false confidence if it happens to pass (you tested something harder than production, so you stopped looking for the actual bug).
- **Skipping the "drop with no retry" case.** Some delivery-semantics failures are configuration bugs, not consumer bugs — `acks=0` producers, DLQ policies that discard after N attempts, dead consumer groups nobody's redriving. No amount of idempotent-consumer cleverness recovers a message that was genuinely never resent. Have a test (or a documented, deliberate non-test) that names this as an at-least-once *configuration* requirement, not something the consumer can paper over.
- **Asserting on state immediately after a redrive with no timing model.** Real DLQ redrive and retry backoff are asynchronous and have latency. A test written against a real broker (as opposed to this lesson's synchronous fake) that doesn't account for that will pass locally and flake in CI. Pair this pattern with L02's virtual-clock approach — fast-forward through the backoff instead of `sleep`-and-hope.
- **Running one seed and calling it proven.** Twenty seeds isn't a proof either, but one seed is barely a sample. Keep the seed count in the parametrization, run it every CI build, and treat a newly-red seed as a real bug report, not noise to increase the reorder tolerance until it goes away.

## Terms used

- **fault-injecting-fake-broker** — an in-memory stand-in for a real message broker whose delivery behavior (order, duplication, presence) is controllable on command via explicit knobs, so tests can drive specific fault combinations deterministically instead of hoping a real broker happens to misbehave during a test run.
- **idempotent-consumer-test** — a test that delivers the same message more than once and asserts the consumer's observable state and side effects are identical to a single delivery; proves the dedup defense, not just that the code "looks idempotent."
- **out-of-order-delivery-test** — a test that delivers a known set of messages in a shuffled sequence and asserts the consumer's final state matches what fault-free, in-order delivery would have produced; proves the ordering guard, not just that most orderings happen to work.
- **delivery-semantics** — the actual guarantee a broker configuration provides about how many times and in what order a message is delivered: at-most-once (can silently drop), at-least-once (can duplicate, never silently drops), or effectively-once (at-least-once delivery plus a consumer built and tested to be duplicate- and reorder-safe).
- **dedup store / idempotency key** — the durable record of "message ids already processed," checked before applying any effect; the idempotency key is the field used for that lookup (broker message id for delivery-level dedup, a business/client-supplied token for request-level dedup).
- **ordering guard** — a per-entity monotonic sequence check (offset, version number) that rejects a message as stale if a message with an equal-or-higher sequence for the same key has already been applied.
- **DLQ redrive** — manually or automatically replaying messages that landed in a dead-letter queue (or otherwise failed to deliver) back through the consumer, after the original delivery window has already closed.
- **partition ordering** — the scope at which a broker's ordering guarantee actually applies (typically per-partition or per-key), as distinct from a false assumption of global, topic-wide ordering.

## Going deeper

This lesson sits directly next to L01 in spirit: a delivery-semantics test suite that passes under twenty seeds is still a sample of the interleaving space, not a proof — see **[[./L01-sampling-not-proof.md]]** for why the seed count and the "what does green actually mean" framing matter here too. When the drop-then-retry test needs to model real backoff timing instead of a synchronous redrive call, reach for the virtual-clock pattern in **[[./L02-virtual-clocks.md]]**. The stress/soak discipline of running many seeds and treating a new failure as a real bug, not noise, is the same habit built in **[[./L03-provoking-races.md]]**, aimed at thread interleaving instead of message ordering.

Moving forward from this lesson: **[[./L05-eventual-consistency.md]]** takes the same "converge to a correct end state regardless of arrival order" idea and scales it from one consumer reading one broker to multiple replicas reconciling with each other — poll-until-converged assertions and conflict resolution are the natural next step once single-consumer delivery semantics are solid. **[[./L06-network-fault-injection.md]]** generalizes fault injection from "this one broker's delivery" to the whole network layer (partitions, latency, partial failure) via fault-injecting proxies. **[[./L07-realtime-streaming-testing.md]]** applies the same instinct to long-lived streaming connections — reconnection, backpressure, fan-out ordering — which is delivery semantics under a persistent connection instead of a queue. If you need something stronger than "matches a canonical run," **[[./L09-linearizability-verification.md]]** covers recording real operation histories and checking them against a named consistency model instead of one hand-picked invariant. And **[[./L10-testability-by-construction.md]]** is where this stops being one team's clever test fixture and becomes an org-wide convention — injectable broker clients and idempotency scaffolding available by default, not retrofitted per service after the first duplicate-charge incident.

For the surrounding corpus: **[[../message-queues/_index.md]]** covers broker mechanics and configuration (ack modes, partitioning, DLQ policy) that this lesson assumes; **[[../distributed-systems/_index.md]]** and **[[../concurrency/_index.md]]** cover the theory this lesson tests against in practice; **[[../integration-e2e-testing/_index.md]]** and **[[../testing-strategy/_index.md]]** cover where a fake-broker test suite like this one sits relative to unit tests and real-broker integration tests (short version: fake-broker tests are fast and should run on every commit; a smaller number of real-broker tests, e.g. via `testcontainers` against real Kafka/LocalStack SQS, should run less frequently to catch client-library and config drift the fake can't see); **[[../sre-reliability-engineering/_index.md]]** covers what happens when these same faults occur in production instead of in a test harness; **[[../testing-in-ci/_index.md]]** covers seed-replay and flake-quarantine policy for tests that are, by design, probabilistic; and **[[../writing-good-tests/_index.md]]**, **[[../debugging/_index.md]]**, and **[[../quality-assurance/_index.md]]** cover the general test-design and failure-diagnosis skills this lesson specializes for the messaging domain. **[[../websockets/_index.md]]** is the closest relative outside the queue world — persistent-connection delivery has its own ordering and redelivery quirks, picked up fully in L07.
