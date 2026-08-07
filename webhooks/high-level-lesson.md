# Webhooks — The Complete Mini-Course

> One self-contained pass through the whole ladder: how to receive events safely as a consumer, and how to deliver them reliably as a provider. Read this straight through, then use it as the script for a voice Q&A — every term it uses, it defines.

This is a ten-part mini-course, one part per rung of the full ladder. Parts 1-6 are the **consumer** side — you registered a URL with someone else's system and now have to survive whatever hits that URL. Parts 7-10 are the **provider** side — you're the one deciding to fire, and you own the consequences of that decision on the other end. Read them in order the first time; each part assumes everything before it.

Every part follows the same shape: a plain-language explanation of the mechanism, a worked example showing it in a concrete scenario, and a few questions to check you actually absorbed it — say your answer out loud before checking.

---

## Part 1 — What Is a Webhook
**Handle:** *"Don't call us — we'll call you."*

### The mechanism

Two systems that need to tell each other about events have exactly two ways to do it: one asks repeatedly, or one announces. Asking repeatedly is polling — "anything new?" sent on a timer, most answers coming back "no," burning requests and CPU on both ends for nothing, and capping how fresh your information can ever be at the length of your polling interval. Announcing is a webhook — the system that knows something happened makes an HTTP POST request to a URL the other system registered in advance, and that's the whole transaction. No new protocol, no special infrastructure — just an ordinary HTTP POST, sent in a direction you don't usually think about.

Every webhook has exactly one provider and exactly one consumer for that specific exchange, and the roles have almost nothing in common. The **provider** is whoever detects the event — it owns the list of subscriber URLs, decides when to fire, builds the payload, and has to figure out what happens if delivery fails. The **consumer** is whoever registered a URL to receive it — it owns a public HTTP endpoint, has to prove the incoming request is genuine, and has to do something useful with the payload without stalling the sender. You are almost always one of these per integration, not both — a small company consuming Stripe's webhooks is purely a consumer there; if that same company lets its own customers subscribe to its own events, it becomes a provider too, in a completely separate corner of its codebase.

The single most important structural fact to hold onto: a webhook is not a conversation. The provider doesn't call and wait for an answer to a question — it calls purely to announce something, and the consumer's only real job during that HTTP exchange is to say "received," almost always with just a status code and no meaningful body. Real work the consumer needs to do happens *after* that exchange, not during it — that separation is the whole subject of Part 6. If you catch yourself wanting the consumer to compute something and hand it back in the response body, you don't want a webhook, you want a normal synchronous API call in the other direction.

Four questions tell you whether webhooks are even the right shape for a given integration: does the consumer need to react the moment something happens, without asking? Does the provider know the consumer's URL ahead of time (registered via dashboard or API)? Can the consumer run a publicly reachable HTTP endpoint (a browser tab can't — no stable inbound address; you'd need a backend relay)? And is a fire-and-forget notification enough, or does the caller need a real answer back? If all four hold, you've got the right shape, and everything from here on is about doing that shape safely.

### Worked example

A payments company detects that an invoice was just marked paid inside its own database. It could make every integrated customer poll `GET /invoices/4471` every thirty seconds forever, most of those calls returning "still unpaid." Instead it maintains a list of URLs each customer registered — "notify me at `https://mycrm.example.com/hooks/stripe` when invoice status changes" — and the instant the invoice flips to paid, it POSTs `{"event": "invoice.paid", "invoice_id": 4471, ...}` to that URL. The customer's CRM endpoint receives that POST, returns `200 OK`, and only then does something with the news. No polling loop ever ran; the CRM found out within milliseconds of the actual event, at the cost of having to run a reachable server.

### Check yourself

1. Why does a webhook fire the exact opposite HTTP direction of a normal API call, and what problem does that flip solve?
2. A teammate wants a webhook to notify a browser tab the instant an order ships. What's structurally wrong with that plan, and what would you build instead?
3. True or false: the response body a consumer sends back after receiving a webhook usually carries data the provider reads and uses. Why?

---

## Part 2 — Receiving the POST
**Handle:** *"It's just a URL that answers the door and says 200."*

### The mechanism

Standing up a receiving endpoint is, mechanically, nothing you haven't done before: a route on your server, listening for POST requests, that parses whatever body arrives and returns a status code. The two things worth being deliberate about are what you do with the payload once it's parsed, and what your response status code actually communicates to the sender.

A webhook payload typically carries at minimum an **event type** (a string like `invoice.paid` or `pull_request.merged` telling you what happened) and an **object** — the data describing the thing the event happened to. Real providers usually wrap this in some kind of envelope: an event ID, a timestamp, the type, and a nested object or data field. Your handler's first job is routing on that event type — most providers send you every event type you've subscribed to at one URL, and your code has to dispatch `invoice.paid` one way and `invoice.voided` another, ignoring types you don't care about (return 200 for those too — an event type you don't handle isn't an error, it's just noise you skip).

The response status code is a signal, not decoration, and providers act on it. A `2xx` response means "received, don't resend." Anything else — a `4xx`, a `5xx`, a timeout, a connection refused — tells the provider the delivery failed, and most providers with any reliability guarantee will retry a failed delivery on a schedule (this is the seed of Part 5's whole subject: retries mean you will eventually receive the same event more than once, on purpose, by design). So your endpoint's contract with the outside world is exactly this: accept the POST, parse what you can, return 200 if you're going to consider this event handled, return something else if you genuinely want it retried. Don't return 200 reflexively before you've looked at whether you could actually process the payload — that trains the provider to believe delivery succeeded when it didn't, and most providers won't give you a second chance once they've marked something delivered.

### Worked example

A CI platform sends `pull_request.opened`, `pull_request.merged`, and `pull_request.closed` events to one registered URL, `https://ci.example.com/hooks/github`. The handler parses the JSON body, reads `payload.type`, and only actually does anything for `pull_request.merged` — triggering a build. For the other two types it still returns `200 OK` immediately (it recognized the event, chose to ignore it, and doesn't want a retry). If the database write that records "a build was queued for this merge" throws an exception, the handler returns `500`, and the CI platform's dashboard shows that delivery as failed, queuing it for a retry per its own retry policy.

### Check yourself

1. What does a `200` response actually tell the sending system, and what does a `500` tell it?
2. Your handler receives an event type it's never seen before. Should it return an error status or a 2xx? Why?
3. If your handler returns `200` before actually finishing whatever work the event triggers, what could go wrong later if that work then fails?

---

## Part 3 — Verifying the Sender
**Handle:** *"Anyone can POST to your URL — make them prove it was them."*

### The mechanism

Your endpoint from Part 2 accepts a POST from literally anyone. There's no login, no session, nothing tying the request to the provider you registered with — it's a public URL sitting on the internet, and public URLs get found by scanners, leak into logs, and show up in browser history and error trackers. Anyone who discovers your endpoint can POST a fake `payment.succeeded` event and your system will mark an order paid on command.

The fix is HMAC — Hash-based Message Authentication Code. You and the provider share a secret known to no one else. When the provider sends a webhook, it computes a keyed hash over the exact bytes of the request body using that secret, and attaches the result as a header. You recompute the same hash over the same bytes with the same secret and compare. A match proves the request was produced by someone holding the secret; a mismatch means reject it before it touches business logic. This is not encryption — the payload is still readable plaintext to anyone who intercepts it. HMAC gives you authenticity (this came from someone with the secret) and integrity (the bytes weren't altered), which is exactly the problem you have — the threat here is forgery, not eavesdropping (TLS already covers eavesdropping).

Two details make or break a real implementation. First: you must hash the *exact raw bytes* of the body, before any JSON parsing. If your framework auto-parses the body and you re-serialize it with `JSON.stringify()` before hashing, you get different bytes — different key ordering, different whitespace — and the signature will never match, no matter how correct your secret is. This single mistake causes more "verification is broken" tickets than any actual cryptography problem. You have to capture the raw body before your framework's JSON middleware consumes it. Second: comparison must be constant-time. A naive `==` or `===` on two strings short-circuits — it returns false the instant it hits a mismatched byte, which means comparison time leaks how many leading bytes were correct. That's a real, exploitable timing side channel: an attacker who can send enough requests and measure latency can recover a valid signature byte by byte without ever guessing the secret outright. Every language ships a constant-time compare for exactly this reason (`crypto.timingSafeEqual` in Node, `hmac.compare_digest` in Python) — use it, never write your own.

Some providers sign more than just the body — Stripe, for instance, signs `timestamp + "." + raw_body`, which is what enables the replay protection covered next in Part 4. Whatever the provider's docs specify as "the message," hash exactly that — get the concatenation format wrong and every signature fails for the identical reason a re-serialized body fails: different bytes in, different hash out.

### Worked example

A payroll platform issues your integration a 32-byte secret, `whsec_9f2a...`, when you register your webhook URL. Every delivery arrives with an `X-Signature` header. Your endpoint's middleware captures the raw body as a byte buffer (not yet parsed), computes `HMAC-SHA256(secret, raw_body)`, hex-encodes the result, and compares it to the header value using `crypto.timingSafeEqual`. A forged request — say, a security scanner POSTing a guessed payload with a random signature — fails that comparison and gets a `401`, discarded before your JSON parser ever touches it. A genuine request from the payroll platform, whose body you never modified in transit, matches and proceeds to Part 2's routing logic.

### Check yourself

1. Why does hashing "the same JSON data" fail even when the underlying data is identical to what the provider sent?
2. What does HMAC verification prove about a request, and what does it explicitly not prove?
3. Why is `signature1 === signature2` a security bug even if every one of your tests passes with it?

---

## Part 4 — Rejecting Replays
**Handle:** *"A valid signature you've already seen is an attack."*

### The mechanism

Part 3 stops forged requests. It does nothing to stop a *genuine*, correctly-signed request from being captured and resent later by someone else. If an attacker gets hold of one valid, signed webhook delivery — sniffed off an insecure network, leaked in a log file, replayed from a compromised proxy — the signature on that captured request is still perfectly valid. Your endpoint from Part 3 will happily accept it a second time, a year later, from anywhere. That's a replay attack, and signature verification alone has no way to detect it, because nothing about the signature says *when* it's valid — it only says *who* produced it.

Two independent defenses close this gap, and you generally want both. The first is a **freshness window**: the signed message includes a timestamp (this is why some providers sign `timestamp + "." + body` rather than body alone — the timestamp has to be inside what's hashed, or an attacker could just swap in a fresh timestamp without invalidating the signature). Your endpoint checks that timestamp against the current time and rejects anything older than some tolerance — five minutes is a common default, generous enough to absorb real network delay and clock skew, tight enough that a captured request has a narrow window to be replayed inside. Reject too, symmetrically, timestamps that are suspiciously far in the *future* — that's usually a clock problem or a malformed forgery attempt, not a legitimate delayed delivery.

The second defense is a **seen-event-ID set**. Every event a provider sends should carry a unique event ID. Your endpoint tracks IDs it has already successfully processed — in a database table, a fast key-value store, whatever fits your infrastructure — and if an incoming event's ID is already in that set, you reject or no-op it, even if the signature and timestamp both check out. This catches replays *inside* the freshness window too, which the timestamp check alone can't do: an attacker who captures a request and resends it ninety seconds later is still inside a five-minute freshness window, and only the seen-ID check stops that.

These two checks solve different problems and neither substitutes for the other. The timestamp check bounds *how long* a captured signature stays exploitable. The seen-ID check stops a captured signature from being used *more than once*, even within that window. Together, an attacker who captures one valid delivery gets, at best, a few minutes to attempt a single replay before both defenses close on them — and the ID check closes even that.

### Worked example

A ticketing platform signs `X-Timestamp: 1721000000` and `X-Signature: hmac(secret, "1721000000." + raw_body)`. Your endpoint recomputes the signature over that same concatenation, then checks `abs(now - 1721000000) < 300` (a five-minute window) before even looking at business logic. It also records `event_id: "evt_8831"` from the payload into a `processed_events` table with a unique constraint on the ID, immediately after successful processing. Six weeks later, an attacker who intercepted a copy of that exact request off a misconfigured logging pipeline replays it byte-for-byte, signature and all. The timestamp check rejects it outright — 1721000000 is six weeks stale. Even if the attacker had replayed it ninety seconds after interception, inside the freshness window, the `processed_events` lookup would find `evt_8831` already recorded and reject it as a duplicate.

### Check yourself

1. Why doesn't a valid HMAC signature, by itself, prove a request isn't a replay?
2. You implement only the timestamp/freshness check, no seen-ID tracking. Describe a concrete attack this still leaves open.
3. Why does the timestamp have to be part of what's hashed, rather than just a plain header your endpoint reads separately?

---

## Part 5 — Handling Duplicates
**Handle:** *"At-least-once means you WILL get it twice — make twice equal once."*

### The mechanism

This part sounds like Part 4 but solves a different problem. Replay protection defends against a *malicious* resend of a captured request. This part is about *legitimate* resends the provider itself makes, on purpose, because of a guarantee almost every reliable webhook provider makes: **at-least-once delivery**. If the provider doesn't get a clean `2xx` back — a timeout, a `5xx`, a dropped connection, your server restarting mid-request — it will resend the same event later, with the same event ID and a fresh, validly-signed request. That's not an attack; that's the provider honoring its promise not to silently drop events. But it means your endpoint absolutely will, at some point, receive the identical event twice, both times perfectly genuine.

The consequence: if your handler for `payment.succeeded` runs `credit_account(+50)` every time it's invoked, and the provider retries that delivery because your first response was slow enough to look like a timeout even though you'd actually finished processing, the account gets credited twice for one payment. This is why "at-least-once" is a much weaker guarantee than it sounds — it guarantees you'll never silently miss an event, at the direct cost of guaranteeing you'll sometimes see one more than once. The system has to be built assuming duplicates arrive, not hoping they won't.

Two techniques combine to solve this, and they operate at different layers. **Deduplication on event ID** is the same seen-ID tracking from Part 4, but now serving double duty — reused here not to catch attackers but to catch the provider's own legitimate retries. Before processing an event, check whether its ID has already been processed; if so, return `200` immediately (acknowledge it, so the provider stops retrying) without repeating the side effect. The second, more fundamental technique is making the downstream operation itself **idempotent** — designed so that applying it more than once produces the same result as applying it once, independent of whether your dedup check even ran. `credit_account(+50)` is not idempotent — run it twice, balance moves twice. `set_account_balance(current + 50, expected_previous=X)` guarded by a conditional check, or `INSERT ... ON CONFLICT (event_id) DO NOTHING` as the actual write, is idempotent — a second attempt either no-ops or fails the precondition safely, no matter what caused the second attempt.

Deduplication and idempotency aren't redundant — they're layered defense. Dedup is a fast-path optimization that avoids re-running your handler at all for a known-duplicate event ID. Idempotent writes are the safety net for everything dedup can't catch: a race where two duplicate deliveries arrive close enough together that both pass the "have I seen this ID" check before either has recorded it, a dedup store that itself has a bug or an outage, or a duplicate that arrives with a *different* event ID because the provider's own systems generated two IDs for one logical event (rarer, but it happens). If your actual database write is idempotent, none of those edge cases can double-apply an effect — the dedup check just means you skip the wasted work sooner in the common case.

### Worked example

An e-commerce platform receives `order.paid` webhooks and needs to mark the order paid and email a receipt exactly once, even though the provider might deliver the same `order.paid` event twice. The handler does two things: it performs the write as `UPDATE orders SET status = 'paid' WHERE id = $1 AND status != 'paid'` — a write that's a no-op if the order is already marked paid, so a second delivery changes nothing — and it wraps the receipt-email send in `INSERT INTO sent_receipts (event_id) VALUES ($1) ON CONFLICT DO NOTHING RETURNING *`, only sending the email if that insert actually returned a row. The first delivery updates the status and inserts a fresh row, so the email sends. A duplicate delivery of the same event ID finds the order already `paid` (the UPDATE touches zero rows) and finds the `sent_receipts` insert conflicts (returns nothing), so no second email goes out — the handler still returns `200` either way, because from the provider's perspective, the event was handled.

### Check yourself

1. What specifically does "at-least-once delivery" guarantee, and what does it explicitly not guarantee?
2. Why isn't checking a seen-event-ID set, by itself, a complete solution to the duplicate-delivery problem?
3. Rewrite `credit_account(user_id, +50)` as an idempotent operation using an event ID, in a sentence or two of pseudocode.

---

## Part 6 — Fast-Ack, Async Processing
**Handle:** *"Answer the door fast, then do the work in the back room."*

### The mechanism

Every provider enforces a response timeout on webhook deliveries — often just a handful of seconds. If your handler does real work synchronously inside the request — calling a third-party API, running a report, sending a batch of emails — you're racing that timeout every single delivery. Slow down once (a downstream API hiccups, a database connection pool is briefly exhausted) and the provider times out waiting for your response, marks the delivery failed, and retries it — now you've got the original slow request possibly still finishing *and* a retry running the same slow work again, concurrently, against the same event. This is a retry storm you built yourself, and it compounds under load instead of recovering from it, because the busier your system gets, the slower each handler runs, the more retries pile up, the busier your system gets.

The fix is a strict two-phase split. **Phase one, synchronous, inside the HTTP handler**: verify the signature (Part 3), check freshness and dedup (Parts 4-5), persist the raw event to durable storage (a database row, a queue message) exactly as received, and return `200` immediately. All of that should complete in single-digit milliseconds — it's writes to fast, local infrastructure, not calls to anything slow or external. **Phase two, asynchronous, outside the HTTP handler entirely**: a separate worker process (or pool of them) reads events off the queue or table you just wrote to and does the actual work — the third-party calls, the report generation, the email sends — on its own schedule, with its own retry logic, completely decoupled from the provider's delivery timeout.

This split buys you more than just speed. Because the worker is decoupled from the inbound HTTP request, it can retry its own failures without the provider ever knowing or caring — a failed downstream API call in phase two doesn't turn into a failed webhook delivery, because phase one already returned 200 truthfully (the event *was* received and durably stored, which is the actual promise a 200 makes). It also means your worker has to tolerate a fact you don't get to opt out of: **out-of-order arrival**. HTTP requests over the internet don't arrive in the order they were sent — network paths differ, retries interleave with fresh deliveries, workers process a backlog at whatever pace they can. If your worker logic assumes `order.created` always arrives before `order.shipped` for the same order, a network hiccup will eventually violate that assumption and your handler needs to either tolerate the "wrong" order (check current state before acting, similar to the idempotent-write pattern from Part 5) or explicitly re-order using timestamps/sequence numbers in the payload rather than trusting arrival order.

### Worked example

A support-ticketing platform receives `message.created` webhooks that need to run a spam-classification model (200-800ms) and then, if legitimate, notify an on-call engineer via a paging API (another network call, unpredictable latency). Done synchronously, a single slow paging-API call risks a provider timeout on every delivery. Instead, the handler verifies the signature, writes the raw payload plus event ID to a `pending_messages` table, and returns `200` — total handler time, about 4ms. A worker pool polls that table continuously, picks up rows, runs the classifier and the paging call outside any deadline the provider imposes, and marks each row processed when done. If the paging API is down for ten minutes, the worker just retries that row on its own backoff — the provider never sees a failed delivery, because delivery genuinely did succeed the moment the row was written.

### Check yourself

1. What specific problem does splitting the handler into a synchronous ack phase and an asynchronous work phase solve that a single synchronous handler can't?
2. Why can a webhook handler not assume events arrive in the same order they were sent, even from a provider that generates them in order?
3. Your phase-two worker's downstream API call fails. Should that failure ever cause the original webhook delivery to look "failed" to the provider? Why or why not?

---

## Part 7 — Becoming a Provider
**Handle:** *"Now you're the one making the call."*

### The mechanism

Everything through Part 6 assumed someone else was sending you events and you had to survive whatever arrived. This part flips the chair: you're now the system detecting events and deciding to notify subscribers, and every guarantee you spent six parts learning to distrust, you now have to actually keep.

Becoming a provider means building three things. First, a **subscription model** — a table of subscriber endpoints, each recording at minimum a URL, which event types that subscriber wants, and a status (active, paused, etc.). This is the data structure your own consumers will register against, the mirror image of "you gave Stripe your URL" from Part 1 — now people give *you* theirs. Second, **per-endpoint signing secrets** — generate a unique, random, high-entropy secret at subscription-creation time for every individual endpoint, never one global secret shared across all subscribers. If one subscriber's secret leaks (their log pipeline, a misconfigured error tracker), only that subscriber's channel is compromised — everyone else's integrity guarantee stays intact. This secret is what lets *your* consumers do the HMAC verification from Part 3 against events *you* send. Third, the actual **emission path**: when an event happens in your system, you look up every active subscription for that event type, build the payload, sign it per-endpoint (same secret used to sign is the one that endpoint received at registration), and POST it — one outbound HTTP call per subscriber, per event.

The moment you emit your first webhook, you've made the same promise Part 5 made you rely on: **at-least-once delivery**. That promise is not automatic — it's an engineering commitment you now own the mechanics of. A naive provider that fires the HTTP POST inline, inside the code path that detected the event, and does nothing if that POST fails, is *not* making an at-least-once guarantee — it's making a best-effort, fire-and-forget guarantee that silently drops events on the first network blip, database timeout, or subscriber outage. Actually keeping the at-least-once promise requires persisting the intent to deliver *before* attempting the HTTP call (so a crash mid-delivery doesn't lose the event), and retrying failed attempts according to a real policy — which is exactly what Part 8 builds. Everything from here to the end of this course is "how do you actually keep the promise you just made."

### Worked example

A project-management SaaS lets customers register webhook URLs against event types like `task.completed` and `project.archived`. Registration creates a row: `endpoint_id`, `url`, `subscribed_events: ["task.completed"]`, `secret: <32 random bytes, generated fresh>`, `status: "active"`. When a task flips to completed inside the app, the event-emission code looks up every active subscription with `task.completed` in its subscribed events, and for each one, builds `{"event": "task.completed", "id": "evt_...", "data": {...}}`, computes `HMAC-SHA256(that_subscriber's_secret, raw_body)`, and — critically — first writes a `delivery` row (`event_id`, `endpoint_id`, `status: "pending"`) to durable storage before making the HTTP call. Only after that row is committed does it attempt the POST. If the process crashes between committing the row and completing the HTTP call, the delivery is still recorded as `pending` and a retry worker (Part 8) will pick it up — the event isn't lost just because the process that detected it died mid-flight.

### Check yourself

1. Why does every subscriber endpoint need its own unique signing secret rather than one shared secret across all subscribers?
2. What makes "fire the HTTP POST inline and do nothing if it fails" not actually an at-least-once guarantee, even though it delivers successfully most of the time?
3. Why does the delivery record need to be durably written *before* the HTTP call is attempted, rather than after?

---

## Part 8 — Retry Budgets and Backoff
**Handle:** *"A dead endpoint should cost you a bounded amount and no more."*

### The mechanism

Part 7 committed you to at-least-once delivery, which is meaningless without an actual retry mechanism behind it. Every failed delivery attempt lands in one of three buckets, and treating them the same is the most common bug in homegrown provider implementations. **Success** — a 2xx came back within your timeout, done. **Retryable failure** — a timeout, connection refused, a 5xx, or a 429 (rate-limited). These mean the subscriber's server is having a bad moment, not rejecting the request itself — try again later. **Non-retryable failure** — a 4xx other than 429 (400, 401, 403, 404, 410). These mean the subscriber's server is fine and is actively telling you the request itself is wrong — a stale secret, an unrecognized event type, a decommissioned endpoint. Retrying an identical request against a 401 will produce the identical 401 forever; it's not resilience, it's a wasted attempt that could've gone to something recoverable.

For the retryable bucket, how long you wait between attempts matters as much as whether you retry at all. Retry too fast and you hammer a server that's already struggling, making its outage worse. Retry too slow and a ten-second blip leaves the subscriber's data stale for an hour. Retry on a fixed schedule and you create a subtler failure: if ten thousand deliveries fail simultaneously during a five-minute outage, and every one of them retries at exactly 1s, 2s, 4s, 8s from its own failure, all ten thousand retries land on the recovering server in the same synchronized instant, every time — you've built a self-inflicted denial-of-service with a clock. **Exponential backoff** — each retry waiting longer than the last, doubling up to a cap — solves the first two problems. **Jitter** — randomizing the actual wait within that computed range instead of using it as a fixed value — solves the third, by spreading retries out instead of letting them arrive in lockstep waves.

None of this works without a **retry budget**: a maximum attempt count, a maximum elapsed time, or both, after which you stop retrying and route the delivery somewhere else rather than trying forever against a subscriber that shut down six months ago. And there's a second, coarser-grained decision layered on top: tracking **endpoint health** independently of any single delivery. If a subscriber has failed its last hundred consecutive deliveries, retrying delivery #101 immediately is optimism you don't have evidence for — you already know, with high confidence, it's going to fail too. A mature provider trips a circuit breaker at that point, pausing all new deliveries to that endpoint until it's re-verified, rather than letting every new event independently burn its own full retry budget against a target you already know is dead. The per-delivery retry budget and the per-endpoint circuit breaker solve different problems and you need both — the budget bounds one delivery's cost, the breaker bounds the *rate* at which new deliveries even get attempted against a known-bad target.

### Worked example

A subscriber's endpoint starts returning `503` for every delivery during a deploy. Attempt 1 fails, classified retryable, backoff computes a random wait between 0-4 seconds (base 2s, doubled once), delivery scheduled for retry. Attempt 2, still `503`, wait randomizes within 0-8s. This continues, each wait roughly doubling and randomizing, until either the subscriber recovers (some attempt returns 2xx, delivered) or the retry budget — say 15 attempts or 48 hours elapsed, whichever comes first — is exhausted, at which point the delivery routes to the dead-letter store from Part 9 instead of retrying a sixteenth time. Separately, the endpoint's `consecutive_failures` counter increments with each failed attempt across *all* its pending deliveries; if it crosses 100, the endpoint flips to `paused` and every subsequent new event for that subscriber — even ones with full retry budget remaining — gets held without ever making an HTTP call, until the subscriber re-verifies or a health check clears the pause.

### Check yourself

1. A delivery gets a `401` on attempt 1. What should attempt 2 look like, and why is that different from a `503`?
2. Why does exponential backoff alone — without jitter — still risk hammering a recovering server?
3. Describe, in one sentence each, the difference between what a retry budget bounds and what a circuit breaker bounds.

---

## Part 9 — Dead-Letter and Manual Replay
**Handle:** *"Every undelivered event stays recoverable, and every delivery stays visible."*

### The mechanism

A retry budget exhausting doesn't mean the event stopped mattering — it means automated delivery gave up, and something needs to happen to the record of that failure other than silently deleting it. A **dead-letter store** is exactly that: a durable table (or queue) holding every delivery whose retry budget ran out, or that hit a non-retryable failure immediately, retaining the full payload, the target endpoint, and the complete history of every attempt made against it — timestamps, status codes, error messages. Nothing about "dead-lettered" means "gone." It means "automated retry stopped; a human or a manual trigger is now the only path forward."

That manual path is the second half of this part: **manual replay tooling**. Once a subscriber fixes whatever was wrong on their end — rotates a secret, redeploys a crashed server, fixes a bug that was 500-ing on a specific payload shape — someone needs a way to say "try that delivery again, right now," without waiting for a fresh event to happen to trigger it naturally. A replay tool takes a dead-lettered delivery (or a whole batch of them for one endpoint) and re-attempts the HTTP call using the original stored payload and original signature — not a freshly re-signed one, because the subscriber's own signature verification (if they follow Part 3's rules) will check the payload bytes, and a re-signed payload with today's timestamp would look like a totally different, oddly-late event rather than the original replayed. Good replay tooling supports single-delivery replay (the subscriber reports one specific missing event) and bulk replay by endpoint (the subscriber says "we were down for three hours, replay everything from that window").

The third piece is **delivery observability**, and it's what makes the first two pieces usable rather than something only an engineer with database access can act on. At minimum, a subscriber (or your own support team acting on their behalf) needs to see, per endpoint: recent delivery attempts with status and timestamp, which deliveries are currently pending retry and when the next attempt is scheduled, which are dead-lettered, and a one-click or one-call way to trigger replay on any of them. Without this, "did you get our webhook for order 4471?" becomes a support ticket that requires someone to manually query a database — with it, it's a self-serve dashboard lookup. This is the payoff for the discipline in Part 8 about persisting every attempt's outcome, not just the latest status — that attempt history is exactly what a delivery-observability view reads.

### Worked example

A billing platform's subscriber reports that `invoice.paid` events stopped arriving for two days. Support pulls up the endpoint's delivery dashboard and sees: 340 deliveries attempted during the window, all failed with connection timeouts, all now dead-lettered (retry budget exhausted after 48 hours per Part 8's policy) because the subscriber's server was mid-migration. The subscriber confirms their new server is live. Support selects all 340 dead-lettered deliveries for that endpoint and triggers a bulk replay — each one re-sent with its original stored payload and original signature, in original event order, hitting the now-healthy endpoint. The dashboard updates live as each replay resolves to `delivered`, giving both support and the subscriber visible confirmation instead of a guess.

### Check yourself

1. Why does replay resend the *original* stored payload and signature rather than building a fresh one with a new timestamp?
2. What specific problem does a self-serve delivery-observability dashboard solve that dead-lettering and replay tooling alone don't?
3. What data does a delivery record need to retain, beyond just "succeeded or failed," for replay and observability to actually work?

---

## Part 10 — Versioning and Delivery Contracts
**Handle:** *"Your payload shape is a promise; delivery order is not."*

### The mechanism

Every payload shape you send as a provider is a contract, whether you write it down as one or not — subscribers write code against the fields you send today, and if you rename a field, change a type, or restructure nesting tomorrow, every subscriber's parser breaks simultaneously, with no warning, the next time an event fires. **Versioning** is how you change payload shape without breaking existing integrations: either an explicit version identifier in the payload or URL path that subscribers pin to (`/webhooks/v2/...` or an `"api_version": "2024-06-01"` field), letting you evolve the `v2` shape while `v1` subscribers keep receiving the old shape unchanged, or strict additive-only evolution (new optional fields are safe to add; renaming, removing, or changing the type of an existing field is not, ever, without a version bump). Pick one discipline and hold to it — the failure mode to avoid is discovering, after the fact, that a "small" field rename silently broke every subscriber's parsing at once.

A second design decision, made once per event type and then lived with for the life of that integration, is **thin versus fat payloads**. A thin payload carries just enough to identify what happened and where to look for details — `{"event": "invoice.paid", "invoice_id": 4471}` — forcing the subscriber to make a follow-up API call to fetch the current full invoice state. A fat payload carries the complete relevant state inline — the whole invoice object, embedded in the webhook itself — so the subscriber never needs a follow-up call at all (this is sometimes called event-carried state transfer). Thin payloads are smaller, simpler to version (less surface area to break), and always reflect current state at fetch time — but they cost the subscriber an extra API call per event, and if that follow-up call happens some time after the event, the state it fetches might already reflect a *later* event too (see below). Fat payloads save that round trip and are self-contained, but they lock in more of your internal data shape as public contract, and they can go stale — the embedded state reflects the moment the event fired, not necessarily the moment the subscriber reads it. Neither is universally correct; pick based on whether subscribers realistically need current state (thin) or a point-in-time snapshot is genuinely what they want (fat), and document the choice so subscribers don't guess wrong.

The last piece ties back to Part 6's out-of-order-arrival lesson from the consumer side, mirrored here from the provider's side: **you cannot promise delivery order**, and you should say so explicitly in your docs rather than let subscribers assume otherwise. Retries, worker-pool concurrency, and network variance all mean two events for the same object can arrive at a subscriber in the opposite order they were emitted — `task.updated` might land after `task.deleted` for the same task, even though it fired first. If your payloads include a sequence number, a version counter on the underlying object, or a precise event timestamp, subscribers *can* reconstruct correct order themselves on their end — but only if you actually give them that data and are explicit that arrival order is not a guarantee. Promising ordering you can't structurally deliver is worse than not promising it at all, because subscribers who trust a false promise build logic that silently corrupts state the first time reality violates it.

Put together, these three decisions — how you version payload shape, how much state you embed, and what ordering guarantees you make (usually: none, explicitly) — are the architectural choices that determine whether your webhook system is something subscribers can build durable integrations against for years, or something that quietly breaks every eighteen months when someone on your team ships a "harmless" field rename.

### Worked example

A CRM provider originally ships `deal.stage_changed` webhooks with `{"deal_id": 91, "new_stage": "closed_won"}` — thin, no version field. Eighteen months later, product wants to add a `previous_stage` field and rename `new_stage` to `stage` for consistency with a new API. Adding `previous_stage` is safe under additive-only discipline — existing subscribers ignore fields they don't recognize. Renaming `new_stage` to `stage` is not safe under that same discipline — it breaks every existing subscriber's parser the instant it ships, silently, with no error on the provider's side because the HTTP delivery still succeeds; only the subscriber's downstream code breaks. The provider instead ships this as `api_version: "2024-06"` opt-in: existing subscribers keep receiving the untouched `v1` shape indefinitely, new subscribers (or ones who explicitly upgrade their subscription's version field) get the renamed, richer `v2` shape. Both versions are generated from the same underlying event, at emission time, so no subscriber's shape depends on a race between two payload-building code paths.

### Check yourself

1. Why is renaming an existing field unsafe even under an "additive-only" versioning discipline, while adding a brand-new optional field is safe?
2. What does a subscriber give up by choosing thin payloads over fat payloads, and what do they give up by choosing the reverse?
3. If you cannot guarantee delivery order, what can you put in the payload that lets a subscriber reconstruct correct order on their own end?

---

## Closing the loop

Ten rungs, one endpoint, two roles. As a consumer: an open POST-accepting URL is worthless until it verifies who's really calling (Part 3), refuses to be fooled by a captured-and-resent request (Part 4), survives being told the same true thing twice (Part 5), and never lets slow downstream work threaten the fast acknowledgment the sender is timing (Part 6) — all sitting on top of just knowing what a webhook structurally is and isn't (Parts 1-2). As a provider, the burden flips: you're the one who has to actually keep the at-least-once promise (Part 7) through a disciplined retry policy that doesn't waste effort on the undeliverable (Part 8), a safety net that keeps every failure recoverable and visible rather than silently lost (Part 9), and a payload contract stable enough that subscribers can build against it for years without you breaking them on a routine change (Part 10).

Almost every real integration bug in this space traces back to skipping one of these ten things, not to getting the HTTP mechanics wrong — the POST-and-200 part was always the easy 20%. The other 80% is trust, duplication, ordering, and the discipline of treating "at-least-once" as a promise you have to engineer, not a phrase you get to assume.

---

## Quick-reference glossary

Use this as a fast lookup during voice Q&A when a term comes up out of order.

- **Webhook** — an HTTP POST a provider sends to a consumer's pre-registered URL, announcing that an event occurred. Push, not pull.
- **Provider** — the system that detects the event, owns the subscriber list, and sends the POST. Also called the sender or publisher.
- **Consumer** — the system that registered a URL and receives the POST. Also called the receiver or subscriber.
- **Endpoint** — the specific URL on the consumer's server that accepts the incoming request.
- **Payload** — the body of the POST, typically JSON, describing the event; usually an envelope with an event type, an event ID, a timestamp, and a data/object field.
- **Event type** — the string identifying what happened (`invoice.paid`, `pull_request.merged`); how a handler routes to different logic per event.
- **Acknowledgment (ack)** — the response the consumer sends back, almost always just a status code, confirming receipt; a 2xx means "don't resend," anything else signals a failed delivery.
- **HMAC (Hash-based Message Authentication Code)** — a keyed hash proving a message was produced by someone holding a shared secret, without revealing the secret itself; used to sign webhook bodies.
- **Shared secret / signing secret** — the random value known only to a provider and one specific consumer/endpoint; the key input to HMAC. Should be unique per endpoint, never reused globally.
- **Raw body** — the exact, unmodified bytes of the request payload as sent over the wire, before any JSON parsing; what HMAC must be computed over, never a re-serialized version.
- **Constant-time comparison** — a comparison that takes the same time regardless of where two inputs first differ, closing the timing side channel a naive `==` opens.
- **Replay attack** — resending a previously captured, validly-signed request to trigger its effect again; defended against with a freshness window plus a seen-event-ID set, not by signature verification alone.
- **Freshness window** — the maximum age a signed timestamp is allowed to have before a request is rejected as stale, bounding how long a captured signature stays exploitable.
- **At-least-once delivery** — the guarantee that an event will be delivered one or more times, never silently dropped — which means duplicates are a designed-in certainty, not a bug.
- **Deduplication** — checking an incoming event's ID against previously-processed IDs and skipping repeat processing; a fast-path defense against both replays and legitimate provider retries.
- **Idempotent operation** — an operation that produces the same result whether applied once or many times; the structural safety net beneath deduplication, catching races and edge cases dedup alone can miss.
- **Fast-ack** — verifying, persisting, and returning 200 within milliseconds, before any slow downstream work runs, so the provider's delivery timeout is never at risk.
- **Out-of-order arrival** — the fact that webhook deliveries (fresh or retried) can reach a consumer in a different order than they were emitted; handlers must tolerate this rather than assume send order equals arrival order.
- **Subscription** — a provider-side record of one consumer endpoint: its URL, which event types it wants, its per-endpoint secret, and its status.
- **Retryable vs. non-retryable failure** — a retryable failure (timeout, 5xx, 429) suggests a transient problem worth retrying; a non-retryable failure (4xx other than 429) means the request itself is invalid and will fail identically forever.
- **Exponential backoff** — increasing the wait between retry attempts geometrically so early retries catch quick blips and later ones stop hammering a genuinely down server.
- **Jitter (full jitter)** — randomizing the actual wait within the backoff-computed range so many simultaneously-failed deliveries don't retry in a synchronized wave.
- **Retry budget** — a bounded limit (max attempts, max elapsed time, or both) on how long a single delivery keeps retrying before it's given up on.
- **Circuit breaker / endpoint health** — a per-endpoint (not per-delivery) tracker that pauses all new deliveries to a chronically failing subscriber, so new events don't each independently burn a full retry budget against a target already known to be dead.
- **Dead-letter store** — durable storage for deliveries whose retry budget was exhausted or that failed non-retryably; nothing is deleted, everything stays recoverable.
- **Manual replay** — deliberately re-attempting a dead-lettered delivery using its original stored payload and signature, either one at a time or in bulk per endpoint.
- **Delivery observability** — a subscriber-facing (or support-facing) view of attempt history, pending retries, and dead-lettered deliveries, making "did we get event X" a self-serve lookup instead of a database query.
- **Versioning (payload contract)** — a discipline (additive-only fields, or explicit version identifiers) for evolving payload shape without silently breaking existing subscribers' parsers.
- **Thin vs. fat payload** — thin sends just enough to identify the event, requiring a follow-up API call for full state; fat embeds the full relevant state inline, trading a possibly-stale snapshot for no round trip.
