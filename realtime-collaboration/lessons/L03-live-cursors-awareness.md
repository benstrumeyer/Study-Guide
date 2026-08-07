# Live Cursors and Awareness
> The cheap, throwaway signals that make a shared room feel alive — and why they must never touch the same pipe as real data.

**Tier:** 3/10 - Awareness | **Lesson handle:** `live-cursors-awareness`

## Intuition

You already built the room (Lesson 1) and you already know who's in it (Lesson 2, presence). Now someone moves their mouse across a shared document, and half a second later a little colored cursor with their name on it glides across your screen too. That's awareness.

Here's the thing that trips people up: it feels like it should be the *same kind of update* as the document content itself. Someone changes something, everyone else finds out — isn't that what Lesson 4's fan-out is for? No. Awareness data is a different animal, and treating it like document data is the single most common mistake in this rung.

Think of the difference between a memo and a wave. A memo — "the paragraph now says X" — has to arrive. It has to arrive in order. It has to arrive exactly once, or the document ends up wrong. If a memo is lost, you resend it, because a lost memo means a wrong document forever.

A wave — someone's hand moving side to side, "hi, I'm here, look over here" — doesn't have to arrive. If you miss one wave because you looked away, you just see the next one and update your mental picture. Nobody resends a wave. Nobody keeps a log of every wave ever thrown. The wave that matters is the most recent one; all the ones before it are worthless the instant a newer one exists.

Cursor positions, text selections, "so-and-so is typing," a hovered cell in a spreadsheet, a paintbrush's current color — these are all waves. They are *high-frequency* (a mouse can generate 60+ position updates a second), *ephemeral* (only the latest value matters, older values are immediately garbage), and *lossy-tolerant* (dropping some of them causes zero data damage — the recipient just sees slightly less-smooth motion).

That combination of properties — frequent, only-latest-matters, safe-to-drop — is what makes awareness a fundamentally different engineering problem than the reconciled, ordered, persisted document state from the rest of this ladder. Solve it with different tools: a separate channel, throttling, coalescing, and client-side interpolation to hide the gaps. Get this rung wrong and one of two things happens — you either flood your authoritative document pipe with garbage that doesn't need guarantees, or you try to guarantee delivery for cursor positions and pay a latency and infrastructure tax for reliability nobody asked for.

## What's actually happening

### Why cursors can't ride the document channel

Your document-update channel (whatever carries edits, in Lesson 4's fan-out and Lesson 5's optimistic-edit machinery) is built for correctness. It probably has, or will grow: ordering guarantees, acknowledgment, retry on drop, a sequence number so the client can detect and fill gaps, maybe persistence so a reconnecting client can replay history. All of that machinery costs something — bandwidth, server memory to buffer un-acked messages, latency while waiting for acks — and none of it is needed for a cursor position that will be stale and irrelevant in 200 milliseconds anyway.

Worse, if you push 60 cursor-position messages a second down a channel built to guarantee ordered, retried delivery, you can start starving or delaying the actual document edits behind a backlog of cursor noise, especially over a constrained connection. So the first architectural decision of this rung is: **awareness data gets its own channel**, separate from the document/mutation channel, with its own (much weaker) delivery contract. On plain WebSockets that might just mean a different message `type` field and a client-side router that treats `type: "cursor"` differently from `type: "op"` from the moment it's parsed — never buffering it, never acking it, always overwriting rather than queueing. On WebRTC it might genuinely be a different data channel, e.g. an unreliable/unordered `RTCDataChannel` for awareness sitting next to a reliable one for document ops.

> **Common misconception:** "It's all going over the same WebSocket anyway, so it's the same channel." The transport can be shared; the *contract* cannot be. What makes something a "separate channel" in this lesson's sense isn't the wire — it's the promise attached to the message. No ordering guarantee, no retry, no ack, no persistence, always-overwrite-with-latest. You can implement that logically over one physical WebSocket by just handling `type: "cursor"` messages differently at both ends. The separation that matters is architectural, not necessarily physical.

### Throttling: don't send every mouse move

A mouse firing `mousemove` events can generate far more updates per second than any human needs to see, and definitely more than you should ship over a network for every remote peer. If you're in a room with 20 people and each broadcasts 60 positions/sec, that's 1200 messages/sec of pure cursor chatter fanning out to everyone — that's the thing that actually falls over first in a naive implementation, not the document logic.

The fix is throttling at the source: cap how often *you* emit an update, regardless of how often the local input event fires. A typical approach is time-based throttling — sample the current cursor position at a fixed interval (something on the order of tens of milliseconds, tuned to feel responsive without flooding the pipe) and send that, discarding the intermediate positions entirely. This is different from debouncing, which waits for movement to *stop* before sending — that would make cursors look laggy and jumpy since you'd only ever see the final resting position after a pause. Throttling keeps a steady trickle of *in-motion* updates so the receiving side has enough data points to animate a smooth path.

### Coalescing: collapse redundant updates before they're sent

Throttling controls *rate*. Coalescing controls *redundancy* — if multiple awareness signals accumulate before the next send window (say the throttle window is 50ms but the cursor moved three times and the selection also changed in that window), you don't send three separate messages. You collapse them into one message carrying the latest state of everything that changed: current cursor position, current selection range, current typing-indicator flag. The receiver only ever needs "what is true *right now*" for this peer's awareness state, never a history of intermediate states. This is the same instinct as coalescing keystroke or resize events in UI programming, applied to network messages instead of DOM events.

A clean way to think about it: awareness state per user is a small mutable record — `{ cursor: {x,y}, selection: [start,end], typing: bool }` — and every broadcast is a full or partial snapshot of that record, keyed by user ID, with a last-write-wins semantic *by field*. There is no operation log for awareness. There is only "the current value," constantly overwritten.

### Interpolation: smoothing gaps on the receiving end

Even with throttling, you're typically sending cursor updates at a much lower rate than screens redraw (a browser repaints far faster than, say, a 15-30Hz cursor update rate). If you just snap the rendered cursor to each new position as it arrives, it looks jerky — a series of teleports rather than motion. The standard fix is client-side interpolation: when a new position arrives, don't jump to it immediately. Animate from the last known position to the new one over roughly the time gap you expect until the next update, so the motion looks continuous even though the underlying data is sparse.

This is the same idea used for remote player movement in real-time multiplayer games (dead reckoning / entity interpolation) applied to cursors: the network gives you sparse ground-truth samples: keyframes; the client's job is to make the space between keyframes look natural. Some implementations go further with a short buffer that deliberately renders slightly in the past (so it always has two real samples to interpolate between rather than extrapolating into the unknown), but for cursors the stakes of getting this slightly wrong are low — worst case a cursor looks a little floaty for a moment.

### Never persisted

Presence (Lesson 2) already established that "who's here" is soft, expiring, reconstructible state — never the system of record. Awareness data is even more disposable: it is not even worth storing for the duration of the session, let alone across sessions. Nobody needs to know that a user's cursor was at coordinate (412, 88) three minutes ago. There's no audit trail, no replay, no "what did their selection look like at 2:14pm" query. If you find yourself writing cursor positions to a database, or even holding more than the single latest value per user in server memory, stop — that's a sign you've drifted from awareness into treating ephemeral data like durable data, which brings back all the cost this rung is designed to avoid.

The server's job for awareness, in the simplest architectures, isn't even to *store* anything meaningfully — it's to receive an update from one client and immediately fan it out to the others in the room, discarding it the moment the next update for that user arrives. Some implementations don't even hold state server-side at all beyond "the last message per user, so a newly-joining client can see current cursors" — everything else is pure relay.

```mermaid
sequenceDiagram
    participant A as Client A (moving mouse)
    participant S as Server (relay)
    participant B as Client B (viewing)

    Note over A: mousemove fires 60x/sec
    A->>A: throttle to ~20/sec,<br/>coalesce cursor+selection
    A->>S: {type: cursor, x, y, sel} (unordered, no ack)
    S->>B: fan out to room (best-effort)
    Note over B: new sample arrives
    B->>B: interpolate from last known<br/>position toward new one
    Note over A,S: next tick — no ack expected,<br/>a dropped packet is simply superseded
    A->>S: {type: cursor, x, y, sel} (newer, overwrites)
    S->>B: fan out (latest wins)
```
**Awareness is a relay of overwritable snapshots, not a delivery-guaranteed log — drops just get superseded by the next tick.**

### How this differs from the rungs on either side

- **Fan-out (Lesson 4)** is about registering interest once and reliably receiving every future *document* update — durable, ordered-enough-to-matter, one-to-N. Awareness reuses the "one client's update reaches N others" shape but throws away every durability guarantee, because losing a cursor update costs nothing.
- **Optimistic edits and reconciliation (Lesson 5)** exist because document edits must eventually agree with the server's authoritative state — there's a "correct" answer to reconcile toward. Awareness has no authoritative state to reconcile with. There's no rollback for a cursor position; whatever arrived last simply *is* the current truth, until superseded.

## The workflow (copy this)

1. **Separate the contract, not necessarily the wire.** Tag awareness messages distinctly (`type: "awareness"` or similar) from mutation/document messages so both ends can route and handle them differently — no ack, no retry, no ordering guarantee, always overwrite.
2. **Throttle at the source.** Pick an emit interval (not a debounce) — sample and send at a fixed cadence regardless of how fast the underlying input events fire. Tune it by feel: too slow looks laggy, too fast wastes bandwidth for no visible smoothness gain.
3. **Coalesce before sending.** Maintain one small local "my current awareness state" record (cursor, selection, typing flag, whatever your product needs). Each throttled tick sends the current snapshot of that whole record, not a queue of individual changes.
4. **Keep server-side state minimal and overwrite-only.** The server (or relay) holds at most "the latest awareness snapshot per user in this room" — enough to hand to a newly-joined client — and nothing more. No history, no persistence, no queue.
5. **Fan out best-effort.** Broadcast to the room without acknowledgment tracking. A client that misses a message just receives the next, newer one.
6. **Interpolate on receipt.** Don't snap the remote cursor/selection to each new sample. Animate from the last rendered position toward the new one over roughly the expected inter-update interval.
7. **Clean up on leave.** When a user's presence expires or they explicitly leave (Lesson 2's territory), remove their awareness state and tell the room to stop rendering their cursor — an orphaned cursor frozen mid-screen is a visible bug, not a cosmetic one.
8. **Never write it to durable storage.** If you catch yourself adding a table or a log for cursor positions, that's a signal you've mis-scoped the rung.

## Produce the artifact

Design (on paper or in a short doc — no need to build it) the awareness slice for a shared document editor room:

1. **Message shape.** Write the JSON shape of one awareness broadcast message, including the fields that distinguish it from a document-op message (e.g., a `type` discriminator, `userId`, `cursor`, `selection`, `typingUntil` — a timestamp, not a boolean, to auto-expire it like presence's heartbeat).
2. **Throttle + coalesce numbers.** State your chosen throttle interval and justify it in one sentence (tradeoff between perceived smoothness and message volume). State what "coalesce" means concretely for your message shape — which fields get merged, and what "latest wins" means when two local changes (cursor moved, then selection changed) land in the same window.
3. **Server responsibility, one paragraph.** Describe exactly what the server holds in memory per room (should be: a map of `userId -> latest awareness snapshot`, nothing more) and what it does on receipt of a new one (overwrite + fan out).
4. **Interpolation sketch.** One paragraph describing what the receiving client does between samples — what it animates, over what duration, and what happens if no new sample arrives before the animation would have finished (does it hold at the last position, or keep drifting — and why holding is almost always correct here).
5. **A one-sentence teardown rule.** What triggers removing a user's awareness state from every other client's screen (tie this explicitly to Lesson 2's presence-timeout/leave event — awareness teardown should ride on presence teardown, not invent its own).

Keep the whole artifact to roughly half a page. The point is proving you can draw the boundary between "guaranteed, ordered, persisted" and "best-effort, latest-wins, disposable" and apply it concretely, not writing production code.

## Pitfalls

- **Sending every raw input event.** Broadcasting on every `mousemove` (or every keystroke for a typing indicator) without throttling is the single fastest way to make a collaboration feature the reason your fan-out falls over, especially as room size grows — the traffic is O(users²) in the worst case (everyone broadcasting to everyone).
- **Debounce instead of throttle.** Debouncing cursor updates (wait until movement stops, then send) produces cursors that only ever appear at rest, arriving late and looking teleported rather than smoothly tracking motion. You want a steady sample rate *during* motion, not a single sample *after* motion.
- **Treating awareness as reliable.** Adding acks, retries, or sequence-number gap-filling to cursor messages is solving a problem that doesn't exist (a dropped cursor update causes no lasting harm) while adding real latency and complexity that does exist.
- **Persisting or logging awareness state.** Writing cursor positions to a database, including them in an audit log, or holding more than the latest snapshot per user server-side. This data has no value after the next update supersedes it.
- **Forgetting to interpolate.** Snapping the remote cursor straight to each new sample without any animation makes the feature look broken even when the underlying network behavior is perfectly correct — this is a pure rendering-layer miss, easy to overlook because the data pipeline "works."
- **Orphaned cursors on disconnect.** Not tying awareness cleanup to presence leave/timeout (Lesson 2) leaves a ghost cursor frozen on everyone else's screen after a user closes their laptop mid-session — a small bug that reads as a big trust problem ("wait, is that person still watching me?").
- **Mixing awareness and document channels under load.** Even if you've logically tagged message types, if they still compete for the same send buffer or the same backpressure budget under a slow connection, a cursor flood can still delay a real edit. If you see this happening, it's a sign the "separate channel" needs to become more physically real (separate socket, separate WebRTC data channel, or at minimum a priority queue that always drains document ops first).
- **Assuming presence and awareness are the same feature.** They're adjacent but distinct: presence answers "who is here" (Lesson 2, low frequency, join/leave/heartbeat); awareness answers "what is this specific present person doing right now, in fine-grained detail" (this lesson, high frequency, continuous). Awareness data is *scoped to* a present user but is not itself presence data.

## Terms used

- **Awareness** — the category of high-frequency, ephemeral, per-user signals shared during a session (cursor position, selection, typing state) that convey "what I'm doing right now" rather than durable content.
- **Lossy channel** — a delivery path with no guarantee that every message arrives; acceptable here because only the newest value ever matters.
- **Throttling** — capping the rate at which updates are emitted to a fixed interval, sampling the current state at each tick regardless of how fast the underlying input fires.
- **Debouncing** — (contrasted, not used here) waiting for input to *stop* before emitting, which produces late, resting-only updates rather than a smooth in-motion trickle.
- **Coalescing** — merging multiple pending local changes into a single outgoing snapshot instead of sending one message per change.
- **Interpolation** — client-side animation that fills the visual gap between two received samples, so sparse network updates render as smooth motion.
- **Last-write-wins (for awareness)** — the newest snapshot for a given user simply replaces the previous one; there's no merge logic because there's no notion of "conflicting" cursor positions.
- **Typing indicator** — a specific, common awareness signal ("so-and-so is typing"), usually itself time-bounded (auto-expires a few seconds after the last keystroke) so it doesn't stick on-screen forever if a client vanishes without sending an explicit "stopped typing" signal.

## Going deeper

- Look at how CRDT-based collaboration libraries (the ones you'll meet properly in Lesson 6) typically ship an awareness protocol as an explicitly separate module from their document sync protocol — that split in real, widely-used implementations is the clearest evidence that this is a load-bearing architectural boundary and not a simplification invented for this lesson.
- If you use WebRTC rather than WebSockets for your document channel, read up on the difference between reliable/ordered and unreliable/unordered `RTCDataChannel` configurations — awareness is close to the textbook use case for the unreliable/unordered mode, the same category of tradeoff games make for player-position updates over UDP-like channels.
- Entity interpolation and dead reckoning in real-time multiplayer games are a deep, well-studied cousin of this problem — a mouse cursor is a much lower-stakes version of "smoothly render a remote entity's position from sparse network samples."

## Check yourself

1. Why can't cursor-position updates safely share the same delivery guarantees (ordering, retry, ack) as document edits — what would go wrong if they did, and what would go wrong if document edits borrowed cursor-style best-effort delivery instead?
2. What's the practical difference between throttling and debouncing, and why does one produce smooth-looking remote cursors while the other produces laggy, teleporting ones?
3. A teammate proposes storing the last hour of cursor positions in the database "in case we want a replay feature someday." Using this lesson's framing, what's wrong with that proposal as a default behavior, and under what different framing might logging positions actually become reasonable?
4. Why does a newly-joined client need the server to hold at least the *latest* awareness snapshot per user, even though awareness is otherwise described as never persisted?
5. What real bug appears on other clients' screens if awareness teardown isn't tied to presence leave/timeout, and why is that bug worse for trust than it looks technically?

<details><summary>Answers</summary>

1. Document edits need to be correct forever — a lost edit means a permanently wrong document, so it's worth the cost of guarantees. A lost cursor update costs nothing because it's immediately superseded by the next one. If document edits used best-effort delivery, edits could be silently lost and documents could permanently diverge between clients. If cursor updates used document-grade guarantees, you'd pay ack/retry/ordering overhead and possibly delay real edits behind a backlog of movement data, for zero durability benefit.
2. Throttling samples and sends at a fixed cadence *during* activity, so the receiver gets a steady trickle of in-motion positions to animate between. Debouncing waits for activity to stop before sending, so the receiver only ever sees where the cursor ended up, arriving late and appearing to "teleport" to its resting spot rather than glide there.
3. Storing history contradicts the core property of awareness data: only the latest value has any value, and there's no notion of "what was true a moment ago" worth keeping. Default behavior should discard superseded values immediately, both to respect that principle and to avoid unbounded storage growth from high-frequency, low-value data. It could become reasonable only under a completely different framing — e.g., a deliberate, product-scoped "session replay" or analytics feature with its own retention policy, sampling rate, and privacy consideration — at which point it's no longer "awareness," it's a new, explicitly durable feature built on top of the same raw signal.
4. Persistence and "server holds a value" aren't quite the same thing. The server keeping the single latest snapshot per user is just enough state to answer "what's true right now" for someone who wasn't in the room a moment ago — it's not a history, not a log, and it gets overwritten on the very next update. That's consistent with "never persisted" (no durable storage, no history) while still being useful in-memory relay state.
5. A cursor frozen at whatever position it was in when the user disconnected, appearing to hover indefinitely on other users' screens. It's worse than a technical glitch because it misleads people about who's actually watching or present — a frozen cursor can make someone feel observed by a person who already left, which is a trust and privacy problem dressed up as a UI bug.

</details>

## TL;DR

- Awareness (cursors, selections, typing indicators) is high-frequency, ephemeral, and safe to drop — treat it nothing like document data.
- Give awareness its own message contract: no ordering guarantee, no ack, no retry, always overwrite with the latest value.
- Throttle at the source (fixed-interval sampling), never debounce (wait-for-stop) — debouncing produces laggy, teleporting cursors.
- Coalesce multiple local changes into one outgoing snapshot per throttle tick instead of one message per change.
- Server-side state for awareness should be at most "latest snapshot per user in this room" — never a history, never durable storage.
- Interpolate on the receiving end to turn sparse samples into smooth-looking motion.
- Tie awareness teardown to presence leave/timeout (Lesson 2) so disconnected users don't leave ghost cursors on screen.
- The architectural boundary that matters is guaranteed-and-durable (document channel) vs. best-effort-and-disposable (awareness channel) — get that split right and the rest of this rung is implementation detail.
