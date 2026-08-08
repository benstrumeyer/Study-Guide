Webhooks. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/high-level-lesson.md)
5. [What Is A Webhook](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/lessons/L01-what-is-a-webhook.md)
6. [Receiving Your First Webhook](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/lessons/L02-receiving-your-first-webhook.md)
7. [Verifying The Sender](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/lessons/L03-verifying-the-sender.md)
8. [Rejecting Replays](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/lessons/L04-rejecting-replays.md)
9. [Handling Duplicates](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/lessons/L05-handling-duplicates.md)
10. [Fast Ack Async Processing](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/lessons/L06-fast-ack-async-processing.md)
11. [Becoming A Provider](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/lessons/L07-becoming-a-provider.md)
12. [Retry Budgets And Backoff](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/lessons/L08-retry-budgets-and-backoff.md)
13. [Dead Letter And Replay](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/lessons/L09-dead-letter-and-replay.md)
14. [Versioning And Delivery Contracts](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/lessons/L10-versioning-and-delivery-contracts.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/webhooks/dictionary.md)


Part 1. Index.

Webhooks.
Event notifications between systems, BOTH directions.

A 10 rung ladder from beginner to mastery.
Rate yourself
The route up (concepts)
Dictionary
High level lesson (mobile mini course)

Lessons.


Part 2. Rubric.

Webhooks, Rate Yourself 1 10.

Event notifications between systems, in both directions: as a consumer receiving them safely, and as a provider delivering them reliably. Read each level's descriptors and find the highest one where every line is honestly true of you without looking it up.

Level 1, Webhooks 101.
You can explain what a webhook is: an HTTP POST one system sends another when an event happens.
You can contrast push (webhook) vs poll (you repeatedly asking "anything new?") and say why push is cheaper and fresher.
You can name three real world webhooks (a payment succeeded, a PR was opened, a message was sent).

Level 2, Receiving the POST.
You can stand up an HTTP endpoint that accepts a POST, parses the JSON body, and returns 200.
You know that returning a non 2xx tells the sender "I failed, retry me," and you don't do that by accident.
You can read a payload and pull out the event type and the relevant object from it.

Level 3, Verifying the Sender.
You can explain why an unauthenticated webhook URL is a hole: anyone who learns it can POST forged events.
You can verify an HMAC signature over the raw request body using a shared signing secret.
You know to compare signatures in constant time and to verify against the exact bytes received, not a re serialized object.

Level 4, Rejecting Replays.
You can explain a replay attack: a valid, correctly signed request captured and re sent.
You verify a signed timestamp and reject deliveries outside a freshness window (e.g. 5 minutes).
You understand why signature verification alone does not stop replay, and what a nonce / seen ID set adds.

Level 5, Handling Duplicates.
You can explain why "at least once" delivery means you will eventually receive the same event twice.
You dedupe on a stable event ID and make the downstream write idempotent, so processing twice equals processing once.
You don't confuse replay protection (security) with idempotency (correctness), you know you need both.

Level 6, Fast Ack, Async Work.
You return 2xx within milliseconds by persisting the raw event and acknowledging, then doing the real work off a queue.
You can explain why doing slow work inside the handler causes timeouts, spurious retries, and duplicate storms.
You design processing that tolerates events arriving out of order and never trusts delivery order for correctness.

Level 7, Becoming a Provider.
You can emit signed webhooks to subscriber endpoints when events occur, with the same signature scheme you'd want to consume.
You can model subscriptions: which endpoint wants which event types, with per endpoint secrets.
You commit to at least once from the sending side and know that means your consumers must dedupe.

Level 8, Retry Budgets.
You retry failed deliveries with exponential backoff plus jitter, not a tight loop.
You cap effort with a bounded attempt/time budget so one dead endpoint can't consume your delivery capacity forever.
You auto disable chronically failing endpoints and can defend timeout, attempt count, and SSRF allowlist choices.

Level 9, Dead Letter & Replay.
You route exhausted deliveries to a dead letter store instead of dropping them, so nothing is silently lost.
You have (or can build) a manual replay tool that re sends a specific event or a range to a specific endpoint.
You expose per delivery observability, attempts, response codes, latency, next retry, that a consumer can self serve to debug.

Level 10, Delivery Contracts.
You treat the payload shape as a versioned public contract and can evolve it (new version, dual ship, deprecate) without breaking consumers.
You decide deliberately between thin payloads (notification + fetch) and fat payloads (event carried state), and can defend the tradeoff.
You can architect a webhook system end to end for both sides, signing, retries, ordering guarantees you will and won't make, DLQ, versioning, and explain every choice.


Part 3. Concepts.

Webhooks, The Route Up.

The endpoint every integration needs and most build unsafely. This ladder climbs the consumer side first (rungs 1 6: receive, verify, and process events you cannot trust), then crosses over to the provider side (rungs 7 10: deliver events reliably and evolve them without breaking anyone). Each rung assumes only the rungs below it.

Rung 1, Webhooks 101.

Concept cluster: What a webhook is; event notifications over HTTP POST; push vs poll; the reverse API mental model; common examples.
Handle: "Don't call us, we'll call you."
Lesson becomes

Rung 2, Receiving the POST.

Concept cluster: Standing up an endpoint; parsing the JSON payload; event type + object; the 2xx acknowledgment and what a non 2xx signals to the sender.
Handle: "It's just a URL that answers the door and says 200."
Lesson becomes

Rung 3, Verifying the Sender.

Concept cluster: The open URL threat; HMAC signatures over the raw body; shared signing secret; constant time comparison; verifying exact received bytes.
Handle: "Anyone can POST to your URL, make them prove it was them."
Lesson becomes

Rung 4, Rejecting Replays.

Concept cluster: Replay attacks; signed timestamps and freshness windows; why a valid signature isn't enough; nonces and seen ID sets.
Handle: "A valid signature you've already seen is an attack."
Lesson becomes

Rung 5, Handling Duplicates.

Concept cluster: At least once means duplicates; dedupe on event ID; idempotent writes; idempotency vs replay protection.
Handle: "At least once means you WILL get it twice, make twice equal once."
Lesson becomes

Rung 6, Fast Ack, Async Work.

Concept cluster: Persist then ack in milliseconds; offloading real work to a queue and workers; why in handler work causes timeouts and retry storms; tolerating out of order delivery.
Handle: "Answer the door fast, then do the work in the back room."
Lesson becomes

Rung 7, Becoming a Provider.

Concept cluster: Emitting signed events; subscription and endpoint modeling; per endpoint secrets; committing to at least once on the sending side.
Handle: "Now you're the one making the call."
Lesson becomes

Rung 8, Retry Budgets.

Concept cluster: Exponential backoff with jitter; bounded attempt/time budgets; delivery timeouts; auto disabling dead endpoints; SSRF allowlists.
Handle: "A dead endpoint should cost you a bounded amount and no more."
Lesson becomes

Rung 9, Dead Letter & Replay.

Concept cluster: Dead letter store for exhausted deliveries; manual replay tooling; per delivery logs; delivery observability the consumer can self serve.
Handle: "Every undelivered event stays recoverable, and every delivery stays visible."
Lesson becomes

Rung 10, Delivery Contracts.

Concept cluster: Payload as versioned contract; thin (notification) vs fat (event carried state) payloads; ordering guarantees you will and won't make; end to end architecture judgment for both sides.
Handle: "Your payload shape is a promise; delivery order is not."
Lesson becomes


Part 4. High Level Lesson.

Webhooks, The Complete Mini Course.
One self contained pass through the whole ladder: how to receive events safely as a consumer, and how to deliver them reliably as a provider. Read this straight through, then use it as the script for a voice Q&A, every term it uses, it defines.

This is a ten part mini course, one part per rung of the full ladder. Parts 1 6 are the consumer side, you registered a URL with someone else's system and now have to survive whatever hits that URL. Parts 7 10 are the provider side, you're the one deciding to fire, and you own the consequences of that decision on the other end. Read them in order the first time; each part assumes everything before it.

Every part follows the same shape: a plain language explanation of the mechanism, a worked example showing it in a concrete scenario, and a few questions to check you actually absorbed it, say your answer out loud before checking.

Part 1, What Is a Webhook.

Handle: "Don't call us, we'll call you."

The mechanism.

Two systems that need to tell each other about events have exactly two ways to do it: one asks repeatedly, or one announces. Asking repeatedly is polling, "anything new?" sent on a timer, most answers coming back "no," burning requests and CPU on both ends for nothing, and capping how fresh your information can ever be at the length of your polling interval. Announcing is a webhook, the system that knows something happened makes an HTTP POST request to a URL the other system registered in advance, and that's the whole transaction. No new protocol, no special infrastructure, just an ordinary HTTP POST, sent in a direction you don't usually think about.

Every webhook has exactly one provider and exactly one consumer for that specific exchange, and the roles have almost nothing in common. The provider is whoever detects the event, it owns the list of subscriber URLs, decides when to fire, builds the payload, and has to figure out what happens if delivery fails. The consumer is whoever registered a URL to receive it, it owns a public HTTP endpoint, has to prove the incoming request is genuine, and has to do something useful with the payload without stalling the sender. You are almost always one of these per integration, not both, a small company consuming Stripe's webhooks is purely a consumer there; if that same company lets its own customers subscribe to its own events, it becomes a provider too, in a completely separate corner of its codebase.

The single most important structural fact to hold onto: a webhook is not a conversation. The provider doesn't call and wait for an answer to a question, it calls purely to announce something, and the consumer's only real job during that HTTP exchange is to say "received," almost always with just a status code and no meaningful body. Real work the consumer needs to do happens after that exchange, not during it, that separation is the whole subject of Part 6. If you catch yourself wanting the consumer to compute something and hand it back in the response body, you don't want a webhook, you want a normal synchronous API call in the other direction.

Four questions tell you whether webhooks are even the right shape for a given integration: does the consumer need to react the moment something happens, without asking? Does the provider know the consumer's URL ahead of time (registered via dashboard or API)? Can the consumer run a publicly reachable HTTP endpoint (a browser tab can't, no stable inbound address; you'd need a backend relay)? And is a fire and forget notification enough, or does the caller need a real answer back? If all four hold, you've got the right shape, and everything from here on is about doing that shape safely.

Worked example.

A payments company detects that an invoice was just marked paid inside its own database. It could make every integrated customer poll every thirty seconds forever, most of those calls returning "still unpaid." Instead it maintains a list of URLs each customer registered, "notify me at when invoice status changes", and the instant the invoice flips to paid, it POSTs to that URL. The customer's CRM endpoint receives that POST, returns, and only then does something with the news. No polling loop ever ran; the CRM found out within milliseconds of the actual event, at the cost of having to run a reachable server.

Check yourself.
Why does a webhook fire the exact opposite HTTP direction of a normal API call, and what problem does that flip solve?
A teammate wants a webhook to notify a browser tab the instant an order ships. What's structurally wrong with that plan, and what would you build instead?
True or false: the response body a consumer sends back after receiving a webhook usually carries data the provider reads and uses. Why?

Part 2, Receiving the POST.

Handle: "It's just a URL that answers the door and says 200."

The mechanism.

Standing up a receiving endpoint is, mechanically, nothing you haven't done before: a route on your server, listening for POST requests, that parses whatever body arrives and returns a status code. The two things worth being deliberate about are what you do with the payload once it's parsed, and what your response status code actually communicates to the sender.

A webhook payload typically carries at minimum an event type (a string like invoice.paid or pull request.merged telling you what happened) and an object, the data describing the thing the event happened to. Real providers usually wrap this in some kind of envelope: an event ID, a timestamp, the type, and a nested object or data field. Your handler's first job is routing on that event type, most providers send you every event type you've subscribed to at one URL, and your code has to dispatch invoice.paid one way and invoice.voided another, ignoring types you don't care about (return 200 for those too, an event type you don't handle isn't an error, it's just noise you skip).

The response status code is a signal, not decoration, and providers act on it. A response means "received, don't resend." Anything else, a, a, a timeout, a connection refused, tells the provider the delivery failed, and most providers with any reliability guarantee will retry a failed delivery on a schedule (this is the seed of Part 5's whole subject: retries mean you will eventually receive the same event more than once, on purpose, by design). So your endpoint's contract with the outside world is exactly this: accept the POST, parse what you can, return 200 if you're going to consider this event handled, return something else if you genuinely want it retried. Don't return 200 reflexively before you've looked at whether you could actually process the payload, that trains the provider to believe delivery succeeded when it didn't, and most providers won't give you a second chance once they've marked something delivered.

Worked example.

A CI platform sends pull request.opened, pull request.merged, and pull request.closed events to one registered URL. The handler parses the JSON body, reads payload.type, and only actually does anything for pull request.merged, triggering a build. For the other two types it still returns immediately (it recognized the event, chose to ignore it, and doesn't want a retry). If the database write that records "a build was queued for this merge" throws an exception, the handler returns, and the CI platform's dashboard shows that delivery as failed, queuing it for a retry per its own retry policy.

Check yourself.
What does a response actually tell the sending system, and what does a tell it?
Your handler receives an event type it's never seen before. Should it return an error status or a 2xx? Why?
If your handler returns before actually finishing whatever work the event triggers, what could go wrong later if that work then fails?

Part 3, Verifying the Sender.

Handle: "Anyone can POST to your URL, make them prove it was them."

The mechanism.

Your endpoint from Part 2 accepts a POST from literally anyone. There's no login, no session, nothing tying the request to the provider you registered with, it's a public URL sitting on the internet, and public URLs get found by scanners, leak into logs, and show up in browser history and error trackers. Anyone who discovers your endpoint can POST a fake payment.succeeded event and your system will mark an order paid on command.

The fix is HMAC, Hash based Message Authentication Code. You and the provider share a secret known to no one else. When the provider sends a webhook, it computes a keyed hash over the exact bytes of the request body using that secret, and attaches the result as a header. You recompute the same hash over the same bytes with the same secret and compare. A match proves the request was produced by someone holding the secret; a mismatch means reject it before it touches business logic. This is not encryption, the payload is still readable plaintext to anyone who intercepts it. HMAC gives you authenticity (this came from someone with the secret) and integrity (the bytes weren't altered), which is exactly the problem you have, the threat here is forgery, not eavesdropping (TLS already covers eavesdropping).

Two details make or break a real implementation. First: you must hash the exact raw bytes of the body, before any JSON parsing. If your framework auto parses the body and you re serialize it with before hashing, you get different bytes, different key ordering, different whitespace, and the signature will never match, no matter how correct your secret is. This single mistake causes more "verification is broken" tickets than any actual cryptography problem. You have to capture the raw body before your framework's JSON middleware consumes it. Second: comparison must be constant time. A naive or on two strings short circuits, it returns false the instant it hits a mismatched byte, which means comparison time leaks how many leading bytes were correct. That's a real, exploitable timing side channel: an attacker who can send enough requests and measure latency can recover a valid signature byte by byte without ever guessing the secret outright. Every language ships a constant time compare for exactly this reason (crypto.timingSafeEqual in Node, hmac.compare digest in Python), use it, never write your own.

Some providers sign more than just the body, Stripe, for instance, signs, which is what enables the replay protection covered next in Part 4. Whatever the provider's docs specify as "the message," hash exactly that, get the concatenation format wrong and every signature fails for the identical reason a re serialized body fails: different bytes in, different hash out.

Worked example.

A payroll platform issues your integration a 32 byte secret, whsec 9f2a., when you register your webhook URL. Every delivery arrives with an header. Your endpoint's middleware captures the raw body as a byte buffer (not yet parsed), computes, hex encodes the result, and compares it to the header value using crypto.timingSafeEqual. A forged request, say, a security scanner POSTing a guessed payload with a random signature, fails that comparison and gets a, discarded before your JSON parser ever touches it. A genuine request from the payroll platform, whose body you never modified in transit, matches and proceeds to Part 2's routing logic.

Check yourself.
Why does hashing "the same JSON data" fail even when the underlying data is identical to what the provider sent?
What does HMAC verification prove about a request, and what does it explicitly not prove?
Why is a security bug even if every one of your tests passes with it?

Part 4, Rejecting Replays.

Handle: "A valid signature you've already seen is an attack."

The mechanism.

Part 3 stops forged requests. It does nothing to stop a genuine, correctly signed request from being captured and resent later by someone else. If an attacker gets hold of one valid, signed webhook delivery, sniffed off an insecure network, leaked in a log file, replayed from a compromised proxy, the signature on that captured request is still perfectly valid. Your endpoint from Part 3 will happily accept it a second time, a year later, from anywhere. That's a replay attack, and signature verification alone has no way to detect it, because nothing about the signature says when it's valid, it only says who produced it.

Two independent defenses close this gap, and you generally want both. The first is a freshness window: the signed message includes a timestamp (this is why some providers sign rather than body alone, the timestamp has to be inside what's hashed, or an attacker could just swap in a fresh timestamp without invalidating the signature). Your endpoint checks that timestamp against the current time and rejects anything older than some tolerance, five minutes is a common default, generous enough to absorb real network delay and clock skew, tight enough that a captured request has a narrow window to be replayed inside. Reject too, symmetrically, timestamps that are suspiciously far in the future, that's usually a clock problem or a malformed forgery attempt, not a legitimate delayed delivery.

The second defense is a seen event ID set. Every event a provider sends should carry a unique event ID. Your endpoint tracks IDs it has already successfully processed, in a database table, a fast key value store, whatever fits your infrastructure, and if an incoming event's ID is already in that set, you reject or no op it, even if the signature and timestamp both check out. This catches replays inside the freshness window too, which the timestamp check alone can't do: an attacker who captures a request and resends it ninety seconds later is still inside a five minute freshness window, and only the seen ID check stops that.

These two checks solve different problems and neither substitutes for the other. The timestamp check bounds how long a captured signature stays exploitable. The seen ID check stops a captured signature from being used more than once, even within that window. Together, an attacker who captures one valid delivery gets, at best, a few minutes to attempt a single replay before both defenses close on them, and the ID check closes even that.

Worked example.

A ticketing platform signs and. Your endpoint recomputes the signature over that same concatenation, then checks (a five minute window) before even looking at business logic. It also records from the payload into a processed events table with a unique constraint on the ID, immediately after successful processing. Six weeks later, an attacker who intercepted a copy of that exact request off a misconfigured logging pipeline replays it byte for byte, signature and all. The timestamp check rejects it outright, 1721000000 is six weeks stale. Even if the attacker had replayed it ninety seconds after interception, inside the freshness window, the processed events lookup would find evt 8831 already recorded and reject it as a duplicate.

Check yourself.
Why doesn't a valid HMAC signature, by itself, prove a request isn't a replay?
You implement only the timestamp/freshness check, no seen ID tracking. Describe a concrete attack this still leaves open.
Why does the timestamp have to be part of what's hashed, rather than just a plain header your endpoint reads separately?

Part 5, Handling Duplicates.

Handle: "At least once means you WILL get it twice, make twice equal once."

The mechanism.

This part sounds like Part 4 but solves a different problem. Replay protection defends against a malicious resend of a captured request. This part is about legitimate resends the provider itself makes, on purpose, because of a guarantee almost every reliable webhook provider makes: at least once delivery. If the provider doesn't get a clean back, a timeout, a, a dropped connection, your server restarting mid request, it will resend the same event later, with the same event ID and a fresh, validly signed request. That's not an attack; that's the provider honoring its promise not to silently drop events. But it means your endpoint absolutely will, at some point, receive the identical event twice, both times perfectly genuine.

The consequence: if your handler for payment.succeeded runs every time it's invoked, and the provider retries that delivery because your first response was slow enough to look like a timeout even though you'd actually finished processing, the account gets credited twice for one payment. This is why "at least once" is a much weaker guarantee than it sounds, it guarantees you'll never silently miss an event, at the direct cost of guaranteeing you'll sometimes see one more than once. The system has to be built assuming duplicates arrive, not hoping they won't.

Two techniques combine to solve this, and they operate at different layers. Deduplication on event ID is the same seen ID tracking from Part 4, but now serving double duty, reused here not to catch attackers but to catch the provider's own legitimate retries. Before processing an event, check whether its ID has already been processed; if so, return immediately (acknowledge it, so the provider stops retrying) without repeating the side effect. The second, more fundamental technique is making the downstream operation itself idempotent, designed so that applying it more than once produces the same result as applying it once, independent of whether your dedup check even ran. is not idempotent, run it twice, balance moves twice. guarded by a conditional check, or as the actual write, is idempotent, a second attempt either no ops or fails the precondition safely, no matter what caused the second attempt.

Deduplication and idempotency aren't redundant, they're layered defense. Dedup is a fast path optimization that avoids re running your handler at all for a known duplicate event ID. Idempotent writes are the safety net for everything dedup can't catch: a race where two duplicate deliveries arrive close enough together that both pass the "have I seen this ID" check before either has recorded it, a dedup store that itself has a bug or an outage, or a duplicate that arrives with a different event ID because the provider's own systems generated two IDs for one logical event (rarer, but it happens). If your actual database write is idempotent, none of those edge cases can double apply an effect, the dedup check just means you skip the wasted work sooner in the common case.

Worked example.

An e commerce platform receives order.paid webhooks and needs to mark the order paid and email a receipt exactly once, even though the provider might deliver the same order.paid event twice. The handler does two things: it performs the write as, a write that's a no op if the order is already marked paid, so a second delivery changes nothing, and it wraps the receipt email send in, only sending the email if that insert actually returned a row. The first delivery updates the status and inserts a fresh row, so the email sends. A duplicate delivery of the same event ID finds the order already paid (the UPDATE touches zero rows) and finds the sent receipts insert conflicts (returns nothing), so no second email goes out, the handler still returns either way, because from the provider's perspective, the event was handled.

Check yourself.
What specifically does "at least once delivery" guarantee, and what does it explicitly not guarantee?
Why isn't checking a seen event ID set, by itself, a complete solution to the duplicate delivery problem?
Rewrite as an idempotent operation using an event ID, in a sentence or two of pseudocode.

Part 6, Fast Ack, Async Processing.

Handle: "Answer the door fast, then do the work in the back room."

The mechanism.

Every provider enforces a response timeout on webhook deliveries, often just a handful of seconds. If your handler does real work synchronously inside the request, calling a third party API, running a report, sending a batch of emails, you're racing that timeout every single delivery. Slow down once (a downstream API hiccups, a database connection pool is briefly exhausted) and the provider times out waiting for your response, marks the delivery failed, and retries it, now you've got the original slow request possibly still finishing and a retry running the same slow work again, concurrently, against the same event. This is a retry storm you built yourself, and it compounds under load instead of recovering from it, because the busier your system gets, the slower each handler runs, the more retries pile up, the busier your system gets.

The fix is a strict two phase split. Phase one, synchronous, inside the HTTP handler: verify the signature (Part 3), check freshness and dedup (Parts 4 5), persist the raw event to durable storage (a database row, a queue message) exactly as received, and return immediately. All of that should complete in single digit milliseconds, it's writes to fast, local infrastructure, not calls to anything slow or external. Phase two, asynchronous, outside the HTTP handler entirely: a separate worker process (or pool of them) reads events off the queue or table you just wrote to and does the actual work, the third party calls, the report generation, the email sends, on its own schedule, with its own retry logic, completely decoupled from the provider's delivery timeout.

This split buys you more than just speed. Because the worker is decoupled from the inbound HTTP request, it can retry its own failures without the provider ever knowing or caring, a failed downstream API call in phase two doesn't turn into a failed webhook delivery, because phase one already returned 200 truthfully (the event was received and durably stored, which is the actual promise a 200 makes). It also means your worker has to tolerate a fact you don't get to opt out of: out of order arrival. HTTP requests over the internet don't arrive in the order they were sent, network paths differ, retries interleave with fresh deliveries, workers process a backlog at whatever pace they can. If your worker logic assumes order.created always arrives before order.shipped for the same order, a network hiccup will eventually violate that assumption and your handler needs to either tolerate the "wrong" order (check current state before acting, similar to the idempotent write pattern from Part 5) or explicitly re order using timestamps/sequence numbers in the payload rather than trusting arrival order.

Worked example.

A support ticketing platform receives message.created webhooks that need to run a spam classification model (200 800ms) and then, if legitimate, notify an on call engineer via a paging API (another network call, unpredictable latency). Done synchronously, a single slow paging API call risks a provider timeout on every delivery. Instead, the handler verifies the signature, writes the raw payload plus event ID to a pending messages table, and returns, total handler time, about 4ms. A worker pool polls that table continuously, picks up rows, runs the classifier and the paging call outside any deadline the provider imposes, and marks each row processed when done. If the paging API is down for ten minutes, the worker just retries that row on its own backoff, the provider never sees a failed delivery, because delivery genuinely did succeed the moment the row was written.

Check yourself.
What specific problem does splitting the handler into a synchronous ack phase and an asynchronous work phase solve that a single synchronous handler can't?
Why can a webhook handler not assume events arrive in the same order they were sent, even from a provider that generates them in order?
Your phase two worker's downstream API call fails. Should that failure ever cause the original webhook delivery to look "failed" to the provider? Why or why not?

Part 7, Becoming a Provider.

Handle: "Now you're the one making the call."

The mechanism.

Everything through Part 6 assumed someone else was sending you events and you had to survive whatever arrived. This part flips the chair: you're now the system detecting events and deciding to notify subscribers, and every guarantee you spent six parts learning to distrust, you now have to actually keep.

Becoming a provider means building three things. First, a subscription model, a table of subscriber endpoints, each recording at minimum a URL, which event types that subscriber wants, and a status (active, paused, etc.). This is the data structure your own consumers will register against, the mirror image of "you gave Stripe your URL" from Part 1, now people give you theirs. Second, per endpoint signing secrets, generate a unique, random, high entropy secret at subscription creation time for every individual endpoint, never one global secret shared across all subscribers. If one subscriber's secret leaks (their log pipeline, a misconfigured error tracker), only that subscriber's channel is compromised, everyone else's integrity guarantee stays intact. This secret is what lets your consumers do the HMAC verification from Part 3 against events you send. Third, the actual emission path: when an event happens in your system, you look up every active subscription for that event type, build the payload, sign it per endpoint (same secret used to sign is the one that endpoint received at registration), and POST it, one outbound HTTP call per subscriber, per event.

The moment you emit your first webhook, you've made the same promise Part 5 made you rely on: at least once delivery. That promise is not automatic, it's an engineering commitment you now own the mechanics of. A naive provider that fires the HTTP POST inline, inside the code path that detected the event, and does nothing if that POST fails, is not making an at least once guarantee, it's making a best effort, fire and forget guarantee that silently drops events on the first network blip, database timeout, or subscriber outage. Actually keeping the at least once promise requires persisting the intent to deliver before attempting the HTTP call (so a crash mid delivery doesn't lose the event), and retrying failed attempts according to a real policy, which is exactly what Part 8 builds. Everything from here to the end of this course is "how do you actually keep the promise you just made."

Worked example.

A project management SaaS lets customers register webhook URLs against event types like task.completed and project.archived. Registration creates a row: endpoint id, url. When a task flips to completed inside the app, the event emission code looks up every active subscription with task.completed in its subscribed events, and for each one, builds, computes, and, critically, first writes a delivery row (event id, endpoint id, ) to durable storage before making the HTTP call. Only after that row is committed does it attempt the POST. If the process crashes between committing the row and completing the HTTP call, the delivery is still recorded as pending and a retry worker (Part 8) will pick it up, the event isn't lost just because the process that detected it died mid flight.

Check yourself.
Why does every subscriber endpoint need its own unique signing secret rather than one shared secret across all subscribers?
What makes "fire the HTTP POST inline and do nothing if it fails" not actually an at least once guarantee, even though it delivers successfully most of the time?
Why does the delivery record need to be durably written before the HTTP call is attempted, rather than after?

Part 8, Retry Budgets and Backoff.

Handle: "A dead endpoint should cost you a bounded amount and no more."

The mechanism.

Part 7 committed you to at least once delivery, which is meaningless without an actual retry mechanism behind it. Every failed delivery attempt lands in one of three buckets, and treating them the same is the most common bug in homegrown provider implementations. Success, a 2xx came back within your timeout, done. Retryable failure, a timeout, connection refused, a 5xx, or a 429 (rate limited). These mean the subscriber's server is having a bad moment, not rejecting the request itself, try again later. Non retryable failure, a 4xx other than 429 (400, 401, 403, 404, 410). These mean the subscriber's server is fine and is actively telling you the request itself is wrong, a stale secret, an unrecognized event type, a decommissioned endpoint. Retrying an identical request against a 401 will produce the identical 401 forever; it's not resilience, it's a wasted attempt that could've gone to something recoverable.

For the retryable bucket, how long you wait between attempts matters as much as whether you retry at all. Retry too fast and you hammer a server that's already struggling, making its outage worse. Retry too slow and a ten second blip leaves the subscriber's data stale for an hour. Retry on a fixed schedule and you create a subtler failure: if ten thousand deliveries fail simultaneously during a five minute outage, and every one of them retries at exactly 1s, 2s, 4s, 8s from its own failure, all ten thousand retries land on the recovering server in the same synchronized instant, every time, you've built a self inflicted denial of service with a clock. Exponential backoff, each retry waiting longer than the last, doubling up to a cap, solves the first two problems. Jitter, randomizing the actual wait within that computed range instead of using it as a fixed value, solves the third, by spreading retries out instead of letting them arrive in lockstep waves.

None of this works without a retry budget: a maximum attempt count, a maximum elapsed time, or both, after which you stop retrying and route the delivery somewhere else rather than trying forever against a subscriber that shut down six months ago. And there's a second, coarser grained decision layered on top: tracking endpoint health independently of any single delivery. If a subscriber has failed its last hundred consecutive deliveries, retrying delivery number 101 immediately is optimism you don't have evidence for, you already know, with high confidence, it's going to fail too. A mature provider trips a circuit breaker at that point, pausing all new deliveries to that endpoint until it's re verified, rather than letting every new event independently burn its own full retry budget against a target you already know is dead. The per delivery retry budget and the per endpoint circuit breaker solve different problems and you need both, the budget bounds one delivery's cost, the breaker bounds the rate at which new deliveries even get attempted against a known bad target.

Worked example.

A subscriber's endpoint starts returning for every delivery during a deploy. Attempt 1 fails, classified retryable, backoff computes a random wait between 0 4 seconds (base 2s, doubled once), delivery scheduled for retry. Attempt 2, still, wait randomizes within 0 8s. This continues, each wait roughly doubling and randomizing, until either the subscriber recovers (some attempt returns 2xx, delivered) or the retry budget, say 15 attempts or 48 hours elapsed, whichever comes first, is exhausted, at which point the delivery routes to the dead letter store from Part 9 instead of retrying a sixteenth time. Separately, the endpoint's consecutive failures counter increments with each failed attempt across all its pending deliveries; if it crosses 100, the endpoint flips to paused and every subsequent new event for that subscriber, even ones with full retry budget remaining, gets held without ever making an HTTP call, until the subscriber re verifies or a health check clears the pause.

Check yourself.
A delivery gets a on attempt 1. What should attempt 2 look like, and why is that different from a?
Why does exponential backoff alone, without jitter, still risk hammering a recovering server?
Describe, in one sentence each, the difference between what a retry budget bounds and what a circuit breaker bounds.

Part 9, Dead Letter and Manual Replay.

Handle: "Every undelivered event stays recoverable, and every delivery stays visible."

The mechanism.

A retry budget exhausting doesn't mean the event stopped mattering, it means automated delivery gave up, and something needs to happen to the record of that failure other than silently deleting it. A dead letter store is exactly that: a durable table (or queue) holding every delivery whose retry budget ran out, or that hit a non retryable failure immediately, retaining the full payload, the target endpoint, and the complete history of every attempt made against it, timestamps, status codes, error messages. Nothing about "dead lettered" means "gone." It means "automated retry stopped; a human or a manual trigger is now the only path forward."

That manual path is the second half of this part: manual replay tooling. Once a subscriber fixes whatever was wrong on their end, rotates a secret, redeploys a crashed server, fixes a bug that was 500 ing on a specific payload shape, someone needs a way to say "try that delivery again, right now," without waiting for a fresh event to happen to trigger it naturally. A replay tool takes a dead lettered delivery (or a whole batch of them for one endpoint) and re attempts the HTTP call using the original stored payload and original signature, not a freshly re signed one, because the subscriber's own signature verification (if they follow Part 3's rules) will check the payload bytes, and a re signed payload with today's timestamp would look like a totally different, oddly late event rather than the original replayed. Good replay tooling supports single delivery replay (the subscriber reports one specific missing event) and bulk replay by endpoint (the subscriber says "we were down for three hours, replay everything from that window").

The third piece is delivery observability, and it's what makes the first two pieces usable rather than something only an engineer with database access can act on. At minimum, a subscriber (or your own support team acting on their behalf) needs to see, per endpoint: recent delivery attempts with status and timestamp, which deliveries are currently pending retry and when the next attempt is scheduled, which are dead lettered, and a one click or one call way to trigger replay on any of them. Without this, "did you get our webhook for order 4471?" becomes a support ticket that requires someone to manually query a database, with it, it's a self serve dashboard lookup. This is the payoff for the discipline in Part 8 about persisting every attempt's outcome, not just the latest status, that attempt history is exactly what a delivery observability view reads.

Worked example.

A billing platform's subscriber reports that invoice.paid events stopped arriving for two days. Support pulls up the endpoint's delivery dashboard and sees: 340 deliveries attempted during the window, all failed with connection timeouts, all now dead lettered (retry budget exhausted after 48 hours per Part 8's policy) because the subscriber's server was mid migration. The subscriber confirms their new server is live. Support selects all 340 dead lettered deliveries for that endpoint and triggers a bulk replay, each one re sent with its original stored payload and original signature, in original event order, hitting the now healthy endpoint. The dashboard updates live as each replay resolves to delivered, giving both support and the subscriber visible confirmation instead of a guess.

Check yourself.
Why does replay resend the original stored payload and signature rather than building a fresh one with a new timestamp?
What specific problem does a self serve delivery observability dashboard solve that dead lettering and replay tooling alone don't?
What data does a delivery record need to retain, beyond just "succeeded or failed," for replay and observability to actually work?

Part 10, Versioning and Delivery Contracts.

Handle: "Your payload shape is a promise; delivery order is not."

The mechanism.

Every payload shape you send as a provider is a contract, whether you write it down as one or not, subscribers write code against the fields you send today, and if you rename a field, change a type, or restructure nesting tomorrow, every subscriber's parser breaks simultaneously, with no warning, the next time an event fires. Versioning is how you change payload shape without breaking existing integrations: either an explicit version identifier in the payload or URL path that subscribers pin to ( or an field), letting you evolve the v2 shape while v1 subscribers keep receiving the old shape unchanged, or strict additive only evolution (new optional fields are safe to add; renaming, removing, or changing the type of an existing field is not, ever, without a version bump). Pick one discipline and hold to it, the failure mode to avoid is discovering, after the fact, that a "small" field rename silently broke every subscriber's parsing at once.

A second design decision, made once per event type and then lived with for the life of that integration, is thin versus fat payloads. A thin payload carries just enough to identify what happened and where to look for details, forcing the subscriber to make a follow up API call to fetch the current full invoice state. A fat payload carries the complete relevant state inline, the whole invoice object, embedded in the webhook itself, so the subscriber never needs a follow up call at all (this is sometimes called event carried state transfer). Thin payloads are smaller, simpler to version (less surface area to break), and always reflect current state at fetch time, but they cost the subscriber an extra API call per event, and if that follow up call happens some time after the event, the state it fetches might already reflect a later event too (see below). Fat payloads save that round trip and are self contained, but they lock in more of your internal data shape as public contract, and they can go stale, the embedded state reflects the moment the event fired, not necessarily the moment the subscriber reads it. Neither is universally correct; pick based on whether subscribers realistically need current state (thin) or a point in time snapshot is genuinely what they want (fat), and document the choice so subscribers don't guess wrong.

The last piece ties back to Part 6's out of order arrival lesson from the consumer side, mirrored here from the provider's side: you cannot promise delivery order, and you should say so explicitly in your docs rather than let subscribers assume otherwise. Retries, worker pool concurrency, and network variance all mean two events for the same object can arrive at a subscriber in the opposite order they were emitted, task.updated might land after task.deleted for the same task, even though it fired first. If your payloads include a sequence number, a version counter on the underlying object, or a precise event timestamp, subscribers can reconstruct correct order themselves on their end, but only if you actually give them that data and are explicit that arrival order is not a guarantee. Promising ordering you can't structurally deliver is worse than not promising it at all, because subscribers who trust a false promise build logic that silently corrupts state the first time reality violates it.

Put together, these three decisions, how you version payload shape, how much state you embed, and what ordering guarantees you make (usually: none, explicitly), are the architectural choices that determine whether your webhook system is something subscribers can build durable integrations against for years, or something that quietly breaks every eighteen months when someone on your team ships a "harmless" field rename.

Worked example.

A CRM provider originally ships deal.stage changed webhooks with, thin, no version field. Eighteen months later, product wants to add a previous stage field and rename new stage to stage for consistency with a new API. Adding previous stage is safe under additive only discipline, existing subscribers ignore fields they don't recognize. Renaming new stage to stage is not safe under that same discipline, it breaks every existing subscriber's parser the instant it ships, silently, with no error on the provider's side because the HTTP delivery still succeeds; only the subscriber's downstream code breaks. The provider instead ships this as opt in: existing subscribers keep receiving the untouched v1 shape indefinitely, new subscribers (or ones who explicitly upgrade their subscription's version field) get the renamed, richer v2 shape. Both versions are generated from the same underlying event, at emission time, so no subscriber's shape depends on a race between two payload building code paths.

Check yourself.
Why is renaming an existing field unsafe even under an "additive only" versioning discipline, while adding a brand new optional field is safe?
What does a subscriber give up by choosing thin payloads over fat payloads, and what do they give up by choosing the reverse?
If you cannot guarantee delivery order, what can you put in the payload that lets a subscriber reconstruct correct order on their own end?

Closing the loop.

Ten rungs, one endpoint, two roles. As a consumer: an open POST accepting URL is worthless until it verifies who's really calling (Part 3), refuses to be fooled by a captured and resent request (Part 4), survives being told the same true thing twice (Part 5), and never lets slow downstream work threaten the fast acknowledgment the sender is timing (Part 6), all sitting on top of just knowing what a webhook structurally is and isn't (Parts 1 2). As a provider, the burden flips: you're the one who has to actually keep the at least once promise (Part 7) through a disciplined retry policy that doesn't waste effort on the undeliverable (Part 8), a safety net that keeps every failure recoverable and visible rather than silently lost (Part 9), and a payload contract stable enough that subscribers can build against it for years without you breaking them on a routine change (Part 10).

Almost every real integration bug in this space traces back to skipping one of these ten things, not to getting the HTTP mechanics wrong, the POST and 200 part was always the easy 20%. The other 80% is trust, duplication, ordering, and the discipline of treating "at least once" as a promise you have to engineer, not a phrase you get to assume.

Quick reference glossary.

Use this as a fast lookup during voice Q&A when a term comes up out of order.
Webhook, an HTTP POST a provider sends to a consumer's pre registered URL, announcing that an event occurred. Push, not pull.
Provider, the system that detects the event, owns the subscriber list, and sends the POST. Also called the sender or publisher.
Consumer, the system that registered a URL and receives the POST. Also called the receiver or subscriber.
Endpoint, the specific URL on the consumer's server that accepts the incoming request.
Payload, the body of the POST, typically JSON, describing the event; usually an envelope with an event type, an event ID, a timestamp, and a data/object field.
Event type, the string identifying what happened (invoice.paid, pull request.merged); how a handler routes to different logic per event.
Acknowledgment (ack), the response the consumer sends back, almost always just a status code, confirming receipt; a 2xx means "don't resend," anything else signals a failed delivery.
HMAC (Hash based Message Authentication Code), a keyed hash proving a message was produced by someone holding a shared secret, without revealing the secret itself; used to sign webhook bodies.
Shared secret / signing secret, the random value known only to a provider and one specific consumer/endpoint; the key input to HMAC. Should be unique per endpoint, never reused globally.
Raw body, the exact, unmodified bytes of the request payload as sent over the wire, before any JSON parsing; what HMAC must be computed over, never a re serialized version.
Constant time comparison, a comparison that takes the same time regardless of where two inputs first differ, closing the timing side channel a naive opens.
Replay attack, resending a previously captured, validly signed request to trigger its effect again; defended against with a freshness window plus a seen event ID set, not by signature verification alone.
Freshness window, the maximum age a signed timestamp is allowed to have before a request is rejected as stale, bounding how long a captured signature stays exploitable.
At least once delivery, the guarantee that an event will be delivered one or more times, never silently dropped, which means duplicates are a designed in certainty, not a bug.
Deduplication, checking an incoming event's ID against previously processed IDs and skipping repeat processing; a fast path defense against both replays and legitimate provider retries.
Idempotent operation, an operation that produces the same result whether applied once or many times; the structural safety net beneath deduplication, catching races and edge cases dedup alone can miss.
Fast ack, verifying, persisting, and returning 200 within milliseconds, before any slow downstream work runs, so the provider's delivery timeout is never at risk.
Out of order arrival, the fact that webhook deliveries (fresh or retried) can reach a consumer in a different order than they were emitted; handlers must tolerate this rather than assume send order equals arrival order.
Subscription, a provider side record of one consumer endpoint: its URL, which event types it wants, its per endpoint secret, and its status.
Retryable vs. non retryable failure, a retryable failure (timeout, 5xx, 429) suggests a transient problem worth retrying; a non retryable failure (4xx other than 429) means the request itself is invalid and will fail identically forever.
Exponential backoff, increasing the wait between retry attempts geometrically so early retries catch quick blips and later ones stop hammering a genuinely down server.
Jitter (full jitter), randomizing the actual wait within the backoff computed range so many simultaneously failed deliveries don't retry in a synchronized wave.
Retry budget, a bounded limit (max attempts, max elapsed time, or both) on how long a single delivery keeps retrying before it's given up on.
Circuit breaker / endpoint health, a per endpoint (not per delivery) tracker that pauses all new deliveries to a chronically failing subscriber, so new events don't each independently burn a full retry budget against a target already known to be dead.
Dead letter store, durable storage for deliveries whose retry budget was exhausted or that failed non retryably; nothing is deleted, everything stays recoverable.
Manual replay, deliberately re attempting a dead lettered delivery using its original stored payload and signature, either one at a time or in bulk per endpoint.
Delivery observability, a subscriber facing (or support facing) view of attempt history, pending retries, and dead lettered deliveries, making "did we get event X" a self serve lookup instead of a database query.
Versioning (payload contract), a discipline (additive only fields, or explicit version identifiers) for evolving payload shape without silently breaking existing subscribers' parsers.
Thin vs. fat payload, thin sends just enough to identify the event, requiring a follow up API call for full state; fat embeds the full relevant state inline, trading a possibly stale snapshot for no round trip.


Part 5. What Is A Webhook.

What Is a Webhook.
An event notification one system POSTs to another over HTTP, push instead of poll, the reverse API.

Tier: 1/10 Webhooks 101 Lesson handle:

Intuition.

You order a package. You have two ways to find out when it arrives.

Option one: refresh the tracking page every ten minutes. Most of those checks come back "still in transit." You're burning your own time and the carrier's servers for a mostly empty answer.

Option two: the carrier texts you the moment it's delivered. You do nothing until the thing you care about actually happens.

That second option is a webhook. It's not a special protocol, a new kind of network call, or a product you buy, it's a convention. When something happens in System A, System A makes an HTTP POST request to a URL that System B gave it in advance, carrying the details of what happened. System B's server sits there like any other web server, waiting for that POST to arrive.

Compare that to the normal way two systems talk: System B asks System A "anything new?" over and over, that's polling. A webhook flips who initiates the request. The system with the news becomes the client; the system that wants the news becomes the server. That's why webhooks get called "the reverse API", same HTTP request/response shape you already know, just with the calling direction flipped.

This lesson is about that shape and why it exists. Nothing here is about security or reliability yet, that's every lesson after this one. Rung 1 is just: what is this thing, structurally, and when do you reach for it.

What's actually happening.

Strip away the branding and a webhook is three ordinary pieces of the web you already know:
A URL you control, sitting on a server you run, waiting to receive requests. This is called an endpoint, a listener, or a receiver.
An HTTP POST request, sent by someone else's server, arriving at that URL. The body is usually JSON, describing something that happened, "invoice.paid", "user.created", "order.shipped."
A response you send back, almost always just an HTTP status code, 200 to mean "got it," with little or no body. The sender doesn't want your data, it wants your acknowledgment.

The word "webhook" itself is just "hook" (a callback, code that runs when something happens) plus "web" (delivered over HTTP instead of, say, an in process function call). It was coined by analogy to hooks in software: a webhook is a hook you configure across the network instead of within one process.

Here's the part that trips people up conceptually: a webhook is not a two way conversation. System A doesn't call System B and wait for an answer to a question. System A calls System B purely to announce something, and System B's only real job in that HTTP exchange is to say "received." Any actual work System B needs to do in response happens after that exchange, not during it (you'll build that separation in Lesson 6). If you find yourself wanting the receiver to send back data System A needs right now, you don't want a webhook, you want a normal API call.

Push vs. poll, concretely.

Polling means the consumer asks repeatedly:

Every poll after the first three was wasted work, a request made, a response computed, a connection opened, for nothing. Multiply that by every consumer polling every provider and you get load on the provider that scales with "how often do people check," not "how often does something actually happen." Polling also has a floor on freshness: if you poll every 5 minutes, you find out about events up to 5 minutes late, no matter what.

Webhooks flip this so the provider only makes a request when there's something to say:

One request, made exactly when needed. The consumer learns about X close to the moment it happened, without ever having to ask. This is why the docs from most platforms with real time integrations, payment processors, chat platforms, CI systems, version control hosts, offer webhooks for events and reserve polling APIs for "give me the current state of everything" queries.

The provider's chair, the consumer's chair.

The most important structural fact in this whole guide, because it decides which half of this book you're reading at any given time: for any one webhook, exactly one side is the provider and exactly one side is the consumer, and they have almost nothing in common.
The provider is whoever's system detects the event. It owns a list of subscriber URLs, decides when to fire, builds the payload, sends the POST, and has to figure out what to do if the POST fails.
The consumer is whoever registered a URL to receive it. It owns the receiving endpoint, has to prove the request is genuine, and has to do something useful with the payload without blocking the sender.

You are usually one of these roles per integration, not both. A small SaaS company consuming Stripe's webhooks is purely a consumer of Stripe's events (Lessons 2 6). If that same company later lets its own customers subscribe to its own events, "notify my Zapier account when a deal closes", it's now also a provider (Lessons 7 10). Nothing stops one company from being a provider for its own product and a consumer of Stripe's, at the same time, in different corners of its codebase. Keep the two hats separate mentally; the failure modes and responsibilities don't overlap much.

The provider initiates the HTTP request; the consumer only ever responds, the opposite of a normal API call where the consumer asks and the provider answers.

It's still just HTTP.

Nothing about a webhook requires new infrastructure. It's a normal HTTP POST, and your receiving endpoint is a normal HTTP server route, the same kind of route you'd write to handle a form submission or a client side fetch call. If you already know how to stand up an endpoint that accepts a POST and returns a status code, you already know 80% of the mechanics. The remaining 20%, spread across the rest of this guide, is about trust (is this request really from who it claims to be), reliability (what if delivery fails or arrives twice), and process design (what happens when the volume of events outpaces how fast you can act on them).
Common misconception: "A webhook is a special kind of API." It isn't an API in the sense of a set of endpoints you call to ask questions and get answers. A webhook is a single unsolicited notification. You don't send a request and wait for a response describing the current state, the provider decides, on its own timeline, to tell you something happened. If you need to ask "what's the status of order 4471 right now," that's a regular API call. If you need to be told the moment order 4471 ships, without asking, that's a webhook. Many real systems offer both: a polling/query API for "tell me the current state" and webhooks for "tell me the moment it changes."

The workflow (copy this).

There's no code to write for this lesson, that starts in Lesson 2, but there is a mental checklist for recognizing when webhooks are the right tool at all, versus polling or a synchronous API call.
Ask: does the consumer need to react to something the moment it happens, without asking? If yes, that's a candidate for a webhook. If the consumer just needs to look something up occasionally on its own schedule, a polling API is simpler and doesn't require the consumer to run a public server.
Ask: does the provider know about the consumer ahead of time? Webhooks require the consumer to register a URL in advance (in a dashboard, via a config API, in a settings page). If the provider has no way to know where to send events, webhooks aren't viable until that registration step exists.
Ask: can the consumer run a reachable HTTP endpoint? The consumer must have a server (or serverless function) with a public URL the provider's servers can reach. A browser tab or a mobile app on a phone generally cannot receive a webhook directly, no stable inbound address. (Real systems route around this with a backend relay or a service like a tunnel/queue in front of the end client, out of scope for this lesson.)
Ask: is a single fire and forget notification enough, or does the caller need a real response? Webhooks carry data one direction and expect back only an acknowledgment. If the provider needs an answer to continue, a computed value, a decision, a redirect, that's a synchronous API call, not a webhook.
If all four check out, you have the right shape. Everything after this lesson is about doing that shape safely and reliably.

Produce the artifact.

No code yet. Produce a short decision writeup (half a page is plenty) for one real or hypothetical integration you're familiar with, answering:
Name the event ("payment succeeded," "PR merged," "file uploaded"). Who detects it first, that's your provider.
Who needs to know, and why does polling not serve them well here (too slow, too wasteful, or both)?
Walk through the four questions in the workflow above for this event. Where does it hold up, where would it break down?
Sketch, in words, not code, what the consumer's endpoint would need to receive: what fields would matter in the payload, roughly?

This isn't busywork: it's the exercise you'll actually do before wiring up any real integration, and it forces you to identify which role (provider or consumer) you're building before you write a line of code.

Pitfalls.
Treating "webhook" as a synonym for "any HTTP callback." Framework callbacks, message queue consumers, and database triggers all "react to events," but only the HTTP POST to a registered URL pattern is a webhook. Keeping the term precise matters once you're troubleshooting, "the webhook didn't fire" means something specific and debuggable (no POST arrived at your endpoint), not a vague catch all.
Expecting a two way conversation. New builders sometimes design their receiving endpoint to compute something and return it in the response body, assuming the provider will read and use it. It won't, most providers discard the response body entirely and only check the status code.
Assuming the request is trustworthy because it hit the "webhook URL." At this rung it's tempting to think knowing the secret URL is enough security. It isn't, URLs leak into logs, browser history, and error trackers. Lesson 3 covers why signature verification is mandatory, not optional.
Forgetting that the provider decides the timing, not you. You can't demand a webhook fire faster or batch differently, that's the provider's design. If your use case needs precise timing control, polling (where you set the interval) may actually serve you better than webhooks.
Building the receiving endpoint like a browser facing page. Webhook endpoints are called by machines, not humans clicking with a session cookie. They need to be reachable without a login flow (though they still need to verify the caller, just not via a browser style session, which is what Lesson 3 covers).

Terms used.
Webhook, an HTTP POST sent by a provider to a consumer's pre registered URL, announcing that an event occurred.
Provider, the system that detects the event and sends the webhook. Also called the sender or publisher.
Consumer, the system that registered a URL and receives the webhook. Also called the receiver or subscriber.
Endpoint, the specific URL on the consumer's server that accepts the incoming POST.
Payload, the body of the POST request, typically JSON, describing the event.
Polling, repeatedly asking a provider "anything new?" on a fixed interval, instead of waiting to be told.
Push vs. pull, push means the data holder initiates contact (webhooks); pull means the data seeker initiates contact (polling, normal API calls).
Acknowledgment (ack), the response the consumer sends back, almost always just a status code, confirming receipt.
Callback URL, another common name for the endpoint URL the consumer registers with the provider.

Going deeper.
Read the webhook documentation of a platform you already use an account with (Stripe, GitHub, Slack, and similar all publish webhooks docs), specifically the page describing available event types and the shape of a payload. You're not implementing anything yet; you're pattern matching what you just learned against a real spec.
Look at that same platform's "events" or "webhooks" settings page in its dashboard, if you have access to one, that registration UI is the human facing version of "the consumer tells the provider its URL ahead of time," described abstractly above.
Keep an eye out, over the next few lessons, for how much of "safe webhook handling" is really just "safe handling of untrusted input arriving over HTTP", the same discipline you'd want for any public facing endpoint, applied to a specific shape of caller.

Check yourself.
In your own words, what makes a webhook different from a regular API call?
Which side, provider or consumer, has to run a publicly reachable HTTP server, and why does that follow from the direction of the request?
Why is polling sometimes still the better choice, even though webhooks deliver news faster?
A teammate says "let's use a webhook so the browser gets notified the instant an order ships." What's wrong with that plan as stated?
True or false: the response body a consumer sends back after receiving a webhook usually carries data the provider needs. Why?

Answers
A regular API call is the consumer asking a question and getting an answer on demand. A webhook is the provider announcing something happened, unprompted, by making the request itself, the direction of "who calls whom" is reversed.
The consumer, because the provider is the one making the HTTP request; whoever receives an HTTP request has to be running a reachable server listening on some URL. The provider only needs outbound network access to reach that URL.
When the consumer needs to control its own check interval, doesn't want to run a public facing server, or only occasionally cares about the current state rather than every change, polling avoids the operational burden of hosting and securing a receiving endpoint, at the cost of some freshness.
A browser tab has no stable, publicly reachable inbound address the provider's servers can send a POST to, it's not running a server. You'd need a backend to receive the webhook and then relay the news to the browser some other way (e.g. a websocket or a client poll against your own backend).
False, providers generally only check the HTTP status code of the response and discard or ignore the body. If you need the provider to receive data back from you, that's a separate, ordinary API call in the other direction, not the webhook response.

TL;DR.
A webhook is an HTTP POST the provider (event source) sends to a URL the consumer registered in advance, push, not pull.
It's built from ordinary parts you already know: a POST request, a listening endpoint, a status code response.
The provider initiates; the consumer only ever responds. There's no two way conversation inside a single webhook exchange.
The response is an acknowledgment (usually just a status code), providers don't read the response body for data.
Polling asks repeatedly and wastes requests on "nothing changed"; webhooks fire only when something actually happens.
You're either the provider or the consumer for any given webhook, rarely both at once for the same event.
A viable webhook needs: an event worth reacting to immediately, prior registration of the consumer's URL, and a consumer able to run a publicly reachable endpoint.
Nothing here is safe yet, trust, replay, duplicates, and ordering are the next five lessons.


Part 6. Receiving Your First Webhook.

Receiving Your First Webhook.
Stand up an endpoint that accepts the POST, parses the body, and returns 200 fast, the non 2xx you send back is the only language you have for talking back to the provider.

Tier: 2/10 Receiving the POST Lesson handle:

Intuition.

You already know how to build an endpoint that serves a client. This is the mirror image: you're building an endpoint that gets called by a server you don't control, on a schedule you don't control, with a payload you didn't ask for at that exact moment.

The mental model that trips people up: they treat the webhook handler like a normal REST endpoint that happens to receive POSTs instead of sending them. It's not. A REST endpoint is called by a client who's waiting on the response and will retry (or not) however it likes, on infrastructure you don't have to think about. A webhook endpoint is called by a provider's delivery system, a piece of infrastructure with its own retry policy, its own timeout, its own opinion about what your response means. Your response isn't just data going back to a caller. It's a signal that gets fed into a state machine on their side: "delivered" or "retry this."

That's the whole lesson in one sentence: your HTTP status code is a control signal, not just a courtesy. Get that right and everything downstream (retries, duplicates, ordering, lessons 4 6) gets easier. Get it wrong and you'll spend weeks debugging "missing" events that were actually delivered three times and silently dropped, or fighting a provider who thinks your server is down when it's actually just slow.

What's actually happening.

When a provider (say, a payments platform, a Git host, or a CRM) fires a webhook, here's the round trip:
Something happens on their side (a charge succeeds, a PR is opened, a contact is updated).
Their delivery system builds an event payload and issues an HTTP POST to the URL you registered.
It waits for your response, but only for a short window, commonly single digit seconds, though the exact number varies by provider and you should always check their docs rather than assume.
If it gets a 2xx status code inside that window, it marks the delivery succeeded and moves on.
If it gets anything else, a 4xx, a 5xx, a timeout, a connection refused, a redirect it doesn't want to follow, it marks the delivery failed, and (depending on the provider) may schedule a retry.

The critical detail: step 3 has a clock on it. If your handler does real work before responding, validates a signature, writes to a database, kicks off an email, calls another API, and any of that is slow, you eat the timeout, the provider marks it failed, and now you're on their retry queue for an event you actually processed successfully. You did the work AND you're about to get it sent to you again. That's the seed of the duplicate processing problem this whole guide eventually has to solve (lesson 5), and it starts right here, at the first endpoint you ever stand up.

For lesson 2 specifically, we're not yet verifying signatures (lesson 3) or deduping (lesson 5), we're building the minimal correct shape: accept, parse, log, ack. But we build it so that adding those later steps doesn't require ripping anything out.

The 200 you send back is a receipt for the provider's records, not a confirmation that you finished your work, decouple them.

Notice what's not in that diagram: your business logic. That's deliberate, and it's the seed of lesson 6 (fast ack, async processing). For lesson 2, "real processing" can just mean logging the payload to console or a file, the point right now is nailing the accept/parse/ack shape, not building the queue yet.

The workflow (copy this).

This is stack agnostic; substitute your framework's syntax but keep the shape.

1. Pick the route and method. POST only. Most providers document the exact path they'll hit (or let you configure it in their dashboard), use that, don't improvise a different verb or path.

2. Read the body as raw bytes/text first, before any JSON parsing.

This is the one instruction in this lesson that's easy to skip and expensive to have skipped. Most web frameworks auto parse JSON bodies for you and hand you a parsed object. That's convenient for regular APIs and a trap for webhooks, because lesson 3 needs the exact raw bytes of the body to verify an HMAC signature, and followed by does not reliably reproduce the original bytes (key ordering, whitespace, number formatting, and unicode escaping can all shift). If you only ever capture the parsed object, you've thrown away the one thing signature verification needs.

So even though lesson 2 doesn't verify anything yet, build the habit now: capture raw body first, then parse a JSON copy from it for your own use.

3. Persist before you acknowledge, acknowledge before you process. Even at this early stage, write the raw payload somewhere durable (a table, a file, a queue) before returning 200. If you ack first and then crash before persisting, you've told the provider "got it" about an event you don't actually have, and depending on the provider, that might be the only copy you ever get, since most providers only replay failed deliveries, not successful ones.

4. Return 2xx only when you've actually accepted the delivery. 200 or 202 are the conventional choices, 202 ("accepted, not yet processed") is arguably the more honest status code for a fast ack pattern, but plenty of providers just check for any 2xx, so 200 is the safe default unless a specific provider's docs say otherwise.

5. Return a real error code when something is actually wrong, and understand what each range tells the provider:
Common misconception: "I should return a 4xx if the payload looks malformed, and a 200 for everything else so I don't get spammed with retries." This inverts the contract. A 4xx says "this specific delivery is permanently wrong, don't resend it as is", appropriate for genuinely unparseable garbage. But if your database is down and you can't persist the event, that's a 5xx (or a timeout), you want the retry. Meanwhile, silently returning 200 for events you failed to process is the fastest way to lose data forever, because most providers treat a 2xx as "never speak of this delivery again."

6. Confirm receipt end to end before moving on. Use the provider's dashboard/CLI to send a test event (most webhook providers offer this, "send test webhook" buttons or a CLI replay tool), or use a generic tool like curl / Postman to POST a synthetic payload shaped like their docs. Check three things: your endpoint returned 2xx, the raw body you stored matches byte for byte what was sent, and the provider's dashboard shows the delivery as succeeded, not just that your server logged something.

Produce the artifact.

Build a minimal receiving endpoint and prove it round trips correctly. Concretely:
Stand up the route in whatever stack you're using, Express, Flask, a serverless function, whatever. Keep it to the shape above: raw body capture becomes parse becomes persist becomes respond.
Log three things per request: the raw body (or its length + a hash, if you don't want to store full payloads yet), the headers, and the timestamp received. You'll need headers in lesson 3, so start capturing them now even though you're not using them yet.
Deliberately send it a malformed payload (truncated JSON, empty body) and confirm it returns 400, not a 500 crash or a silent 200.
Deliberately make your persistence step fail (point it at a database that's down, or just throw inside persist delivery) and confirm your handler returns 5xx, not 200. This is the check that catches the "ack before you're sure" bug before it ships.
Send a real test event from an actual provider's test webhook feature (Stripe CLI, GitHub's "redeliver" button, etc., pick whichever provider you're actually integrating with) and confirm end to end: their dashboard shows success, your log shows the exact payload.

You now have a receiving endpoint that's honest about what it did, which is the only property lesson 3 (signature verification) and lesson 5 (dedup) can be built on top of.

Pitfalls.
Auto parsing middleware eating your raw body. Frameworks that parse JSON globally (e.g. a body parser applied at the app level) often don't expose the pre parse bytes by default. You may need a raw body middleware scoped to just the webhook route, applied before the JSON parser. Check this explicitly, it's invisible until lesson 3 breaks mysteriously.
Doing slow work before responding. Calling out to a third API, writing to a slow store, or waiting on an email send, all before your line, this is exactly what causes provider side timeouts and the failed but actually succeeded double delivery problem. If you can't finish fast, persist and ack, then do the slow part after (formalized in lesson 6).
Treating "returns 2xx" and "processed successfully" as the same event. They're not, and conflating them is the root cause of most webhook bugs in production. Your ack is about receipt, not completion.
Silently swallowing errors and returning 200 anyway. Written by someone trying to stop retry noise. It works, until it's silently eating real failures and you find out weeks later that a whole class of events never got processed and can never be recovered, because the provider thinks they succeeded.
Not handling duplicate/redundant test deliveries during setup. If you're re sending the same test event repeatedly while debugging, you'll see it land in your logs multiple times, resist the urge to "fix" this now by deduping. That's a real problem, but it's lesson 5's problem, with real design tradeoffs (what's the dedup key, how long do you retain seen IDs). Solving it ad hoc here creates code you'll rip out.
Assuming the endpoint is public and unauthenticated is fine "for now." It might be fine for lesson 2's scope, but say explicitly to yourself that you have an open POST endpoint accepting arbitrary payloads from the internet until lesson 3 closes that hole. Don't let "for now" quietly become "in production."
Not checking the provider's actual timeout and retry docs. Every provider is different, how long they wait before treating your response as a timeout, whether they retry on 429, how many retries they attempt (that's lesson 8's territory) all vary. Don't assume; read the specific provider's webhook documentation before you ship.

Terms used.
Delivery, one attempt by the provider to send one event to your endpoint. A single event can have multiple deliveries if earlier attempts failed and were retried.
Ack (acknowledge), returning a 2xx response, telling the provider's delivery system "I have this, stop retrying it."
Raw body, the exact, unparsed bytes of the HTTP request body, as sent over the wire. Needed verbatim for signature verification (lesson 3) because parsing then reserializing can change the bytes.
Idempotent, an operation that produces the same result no matter how many times it's applied. Not the focus of this lesson, but the reason persisting before acking matters: you want "received twice, stored once" to be possible later.
2xx / 4xx / 5xx, HTTP status code classes. 2xx = success, 4xx = client caused error (don't retry as is), 5xx = server caused error (safe to retry). Webhook providers lean on this classification to decide retry behavior, so returning the "wrong class" of code miscommunicates what happened.
Fast ack, the pattern of responding quickly after minimal work (persist only), deferring real processing to happen afterward. Introduced here, formalized in lesson 6.

Going deeper.
Read the actual webhook documentation for whichever provider you're integrating with first, specifically their sections on delivery timeout, retry schedule, and what status codes they treat specially. This varies enough between providers (some retry on any non 2xx, some only on 5xx, some have unique rules for 429) that guessing from a generic guide like this one will get details wrong for your specific case.
Look at how your framework exposes (or hides) the raw request body. This is worth verifying in isolation, with a quick test route, before you build the real handler, it's a five minute check that saves a confusing debugging session in lesson 3.
If your provider offers a CLI based webhook forwarder/tester (several major payment and dev tool platforms do), use it during development instead of exposing a real public URL. It gives you fast local iteration without needing a tunnel or a deployed endpoint.

Check yourself.

Answers
Q: Why does it matter that you capture the raw body before your framework parses it as JSON?
A: Because signature verification (lesson 3) needs the exact bytes the provider signed. Parsing to an object and re serializing can change whitespace, key order, or number formatting, producing bytes that no longer match the signature, even though the "meaning" of the payload is identical.
Q: A provider's delivery system got a 500 back from your endpoint. What does it most likely do next, and why is that actually the outcome you want in this case?
A: It treats the delivery as failed and, per its retry policy, will typically retry. That's what you want if the 500 happened because your persistence step failed, you genuinely didn't receive the event successfully, so you want another shot at it rather than silently losing it.
Q: What's wrong with returning 200 even when your handler failed to persist the event, just to "keep the provider happy" and avoid retry noise?
A: A 2xx tells the provider the delivery succeeded, so it stops retrying and, for most providers, won't resend that event again. If you didn't actually store it, you've now lost that event permanently, the outward appearance of a clean integration is hiding real data loss.
Q: Why shouldn't you do real processing (calling other APIs, sending emails, etc.) before sending your response?
A: The provider's delivery system waits only a short window for a response. Slow work risks a timeout, which the provider treats as a failure and retries, even if your processing actually succeeded, leading to duplicate work on the next attempt. It also just means the provider's request pipeline is now waiting on your slowest downstream dependency.
Q: What's the difference between "the endpoint returned 2xx" and "the event was processed successfully," and why does this lesson insist on keeping them separate?
A: 2xx means "the provider's delivery system can stop tracking this delivery." "Processed successfully" means your business logic actually ran to completion. Conflating them means you either ack before you're sure you've captured the event (risking silent loss) or you delay your ack until real processing finishes (risking provider side timeouts). Keeping them separate is what makes the fast ack pattern in lesson 6 possible.

TL;DR.
Webhook endpoints are POST handlers called by a provider's delivery system, not by a normal client, your response status is a retry control signal, not just data.
Capture the raw, unparsed request body (and headers) before doing anything else, you can't recover it later, and lesson 3's signature check depends on the exact bytes.
Persist the delivery before you acknowledge it; acknowledge before you do real processing.
2xx = "stop retrying, I've got it." 4xx = "don't retry this as is, something about the request itself is wrong." 5xx / timeout = "please retry, something failed on my end."
Never return 2xx for an event you failed to durably capture, that's the most common way webhook integrations silently lose data.
Don't do slow work before responding; slow responses cause provider side timeouts that trigger unwanted retries of events you actually handled.
Verify end to end using the provider's real test delivery tooling, not just your own logs, confirm their dashboard shows success too.
Resist solving duplicate delivery handling here; that's lesson 5, with its own design tradeoffs.


Part 7. Verifying The Sender.

Verifying the Sender.
An open URL is a hole; verify an HMAC signature over the raw body with a shared secret, in constant time.

Tier: 3/10 Verifying the Sender Lesson handle:

Intuition.

Your endpoint from the last lesson accepts a POST, parses JSON, returns 200. It also accepts a POST from literally anyone. There is nothing about the request that ties it to the provider you registered with, no login, no session, no API key in a header that only you and the provider know. It's just a public URL sitting on the internet, and public URLs get found. Scanners crawl for them. Anyone who guesses or leaks your endpoint can POST a fake payment.succeeded event and your system will happily mark an order paid, or a fake user.deleted event and your system will happily delete the account.

The fix providers converge on is the same one used for message authentication everywhere: HMAC. The provider and you share a secret, known only to the two of you. When the provider sends a webhook, they compute a signature, a keyed hash, over the exact bytes of the request body, using that secret, and attach it as a header. You recompute the same hash over the same bytes with the same secret, and compare. If they match, the request could only have been produced by someone holding the secret. If they don't, you reject it before it touches your business logic.

This is not encryption. The payload is still plaintext, anyone can read it. HMAC gives you two things: authenticity (this came from someone with the secret) and integrity (the bytes weren't altered in transit). That's exactly what you need here, because the threat isn't eavesdropping, it's forgery.

What's actually happening.

HMAC stands for Hash based Message Authentication Code. The construction is, but you will never write that by hand. Every language has a standard library implementation (Node's crypto.createHmac, Python's hmac module, Go's ). What you need to understand is the contract, not the internals:
Key: the shared secret. Random, high entropy, generated once per provider consumer pairing (often per endpoint on the provider side, more on that in Lesson 7).
Message: the exact bytes of the HTTP request body, before any parsing.
Output: a fixed length digest, typically hex or base64 encoded, that the provider puts in a header like, or.

The critical, easy to miss detail: you must hash the raw bytes, not a re serialized version of the parsed object. If your framework auto parses the body into a JSON object before your handler runs, and you then call on it to verify, you will get a different byte sequence than what the provider hashed, different key ordering, different whitespace, different number formatting. The signature will never match, and you'll either reject everything (safe but broken) or, worse, someone "fixes" it by disabling verification (broken and dangerous). This single footgun is responsible for more "verification is impossible with this provider" support tickets than any actual cryptography.

The safe comparison matters too. Comparing two strings with or in most languages short circuits: it returns false the instant it finds a mismatched byte. That means the time the comparison takes leaks how many leading bytes were correct. This is a real, exploitable side channel called a timing attack, an attacker who can send many requests and measure response latency can recover the correct signature byte by byte, without ever guessing the secret directly. It's slow (thousands of requests) but it's real, it's been demonstrated against production systems, and it's a two line fix, so there's no excuse. The fix is a constant time comparison, a function that always takes the same amount of time regardless of where the mismatch occurs, typically by XOR ing every byte and accumulating the result rather than returning early. crypto.timingSafeEqual in Node, hmac.compare digest in Python, subtle.ConstantTimeCompare in Go, every ecosystem ships one. Use it. Never write your own byte comparison for this.

Takeaway: the signature is checked against the raw bytes before parsing, and comparison never short circuits, the provider's real request and a forged one are handled by the exact same gate.

Some providers add more to the signed message than just the body, Stripe, for example, signs rather than the raw body alone, which is what enables replay protection (Lesson 4). For this lesson, treat "the message" as whatever the provider's docs say to hash, always the raw body at minimum, sometimes body plus a timestamp or other header value concatenated in a specific order. Get that concatenation format wrong, wrong separator, wrong order, extra whitespace, and every signature fails, for the same "different bytes in, different hash out" reason.
Common misconception: "HMAC verification means the payload is encrypted / private." No. HMAC proves authenticity and integrity, not confidentiality. Anyone intercepting the request can still read the full payload in plaintext. If you need confidentiality too, that's TLS's job (which you should already have via HTTPS), HMAC is solving a different problem: proving the sender knows the secret, not hiding the content.

The workflow (copy this).

This is the shape every HMAC verification middleware follows, regardless of language or provider:
Get the raw body as bytes/string, before your framework parses it. Most web frameworks parse JSON automatically and discard the raw bytes by default, you have to opt into keeping them (e.g., Express's or a verify callback on the JSON parser, Flask's called before request.json is accessed).
Read the signature header the provider sends (name varies, etc.). If it's missing, reject immediately, 400 or 401, don't try to process.
Recompute the HMAC over the raw body (or body+timestamp, per the provider's spec) using your stored secret and their specified hash algorithm (SHA 256 is the near universal default; check the docs, don't assume).
Decode both sides to the same format (both hex, or both bytes) before comparing, mismatched encoding is a common false negative source.
Compare using a constant time function. Never // on raw strings.
On mismatch: reject with a 4xx, log the attempt, do not touch business logic. On match: proceed to parse and process (next lessons).
Store the secret like any other credential, environment variable or secrets manager, never committed, never logged, rotatable without a code deploy.

Takeaway: verification is a gate before parsing, not a check mixed into it, nothing downstream runs until the signature matches.

Produce the artifact.

Build the artifact: harden your Lesson 2 receiver with signature verification, using a fake provider setup you control end to end (you'll need this same rig for Lessons 4 6).
Generate a secret (any random 32 byte value, hex encoded is fine) and store it as an environment variable your endpoint reads, do not hardcode it.
Write a small "sender" script that builds a sample JSON payload, computes, and POSTs it to your endpoint with the signature in a custom header (name it ).
In your endpoint, add middleware/logic that: captures the raw body, reads, recomputes the HMAC, and compares using your language's constant time compare function. Log which path was taken (matched / rejected missing header / rejected mismatch) but never log the secret or the signature values themselves.
Prove it works both ways:
Send a correctly signed request becomes confirm 200 and that your handler's business logic actually ran (log line, DB row, whatever you're using as evidence).
Send the same payload with one byte of the signature flipped becomes confirm 401/400 and that business logic did not run.
Send a correctly signed outer request but then mutate one character of the body after computing the signature (simulating a proxy or middleware that re serializes) becomes confirm this also fails, which proves you're hashing raw bytes and not something re parsed.
Write down, in a sentence, where your secret is stored and how it would be rotated. You don't need to build rotation, just be able to answer it, since Lesson 7 makes you the one issuing secrets.

Pitfalls.
Verifying against the parsed/re serialized body instead of raw bytes. This is the single most common bug. Any middleware, proxy, or "helpful" JSON parser that transforms the body before your verification code sees it will silently break every signature. Symptom: verification "works" in a curl test but fails for real provider traffic that has different key ordering or spacing.
Non constant time comparison. is a timing side channel. It's a small, boring fix, use the standard library constant time compare, but it's the kind of thing that looks fine in review and only matters against a determined attacker.
Trusting the algorithm name from the request instead of pinning it. If a provider header specifies which hash algorithm was used, don't let attacker supplied input choose your algorithm (an analog of the classic JWT bug), hardcode the algorithm your integration expects, per the provider's docs.
Logging the secret or the raw signature during debugging and forgetting to remove it. Signature values themselves aren't as sensitive as the secret, but logging the secret even once (in an env dump, a stack trace, an error message) means you should treat it as compromised and rotate it.
One secret shared across all environments. Using the same webhook secret in staging and production means a leaked staging log can forge production events. Providers typically issue separate secrets per environment/endpoint for exactly this reason.
Skipping verification "temporarily" during development and shipping it that way. The endpoint from Lesson 2 works fine without verification, which makes it tempting to leave the check for "later." Treat an unverified webhook endpoint as equivalent to an unauthenticated admin API, because functionally, that's what it is.
Rejecting after running side effects. Some implementations parse the body, start processing, and check the signature somewhere in the middle. Verification has to be the first gate, before any state changes, full stop.

Terms used.
HMAC (Hash based Message Authentication Code): a keyed hash function that proves a message was produced by someone holding a shared secret, without revealing the secret itself.
Shared secret: a random value known only to the provider and the specific consumer/endpoint; the key input to the HMAC.
Raw body: the exact, unmodified bytes of the HTTP request payload as sent over the wire, before any JSON parsing or transformation.
Signature header: the HTTP header (name varies by provider) carrying the computed HMAC digest, typically hex or base64 encoded.
Constant time comparison: a comparison algorithm that takes the same amount of time regardless of where two inputs first differ, closing the timing side channel that a naive comparison opens.
Timing attack: an attack that infers secret information by measuring how long an operation takes, exploiting comparisons that short circuit on the first mismatch.
Digest / hash output: the fixed length result of the HMAC computation, deterministic for a given key and message.

Going deeper.
Read the "Verify events" section of a real provider's webhook docs you actually plan to integrate with (Stripe, GitHub, Shopify, Twilio all publish clear worked examples with sample code) and compare their exact signed message construction to the generic version taught here, note whether they sign body only or body+timestamp+separator.
Look up your language's constant time comparison function specifically and read its doc comment; confirm it operates on bytes/buffers, not strings, since string to bytes coercion can itself reintroduce timing variance in some runtimes.
Read about HMAC's construction (the nested hash structure mentioned in "What's actually happening") if you want the "why it's secure" story, specifically why it resists the length extension attacks that plain is vulnerable to.

Check yourself.

Questions
Why does verifying the raw body bytes matter more than verifying "the same JSON data"?
What specifically does HMAC verification prove, and what does it not prove, about a webhook request?
Why is a security bug even if it "works" in every test you run?
If your endpoint's signature check always fails against a real provider but always passes in your own test script, what's the most likely cause?
Where does signature verification belong in your request handling pipeline relative to parsing and business logic, and why does that ordering matter?

Answers
Because JSON serialization isn't canonical, key order, whitespace, and number formatting can differ between the bytes the provider actually hashed and any re serialized version your code produces, even if the underlying data is "the same." Hashing anything other than the exact raw bytes produces a different digest and a false rejection (or a "fix" that disables verification).
It proves authenticity (the sender holds the shared secret) and integrity (the bytes weren't altered in transit). It does not prove confidentiality, the payload is still plaintext to anyone who intercepts it, and it doesn't prove the sender's identity beyond "possesses this specific secret."
Because standard string/array equality operators short circuit on the first mismatched byte, making comparison time vary with how many leading bytes are correct. An attacker who can measure response timing across many requests can exploit that variance to recover the correct signature byte by byte, without knowing the secret.
Almost certainly the framework is parsing the body into an object before your verification code runs, and you're hashing a re serialized version instead of the raw bytes, your own test script bypasses this because it sends and hashes the same raw string directly.
It belongs first, before parsing and before any business logic executes. Verification is a gate: an unmatched signature should short circuit the entire request before touching downstream state, otherwise you risk running side effects on an unverified, potentially forged, payload.

TL;DR.
An unauthenticated webhook endpoint is a public write API in disguise, anyone who finds the URL can POST forged events.
HMAC over the raw request body, using a secret shared only with the provider, proves authenticity and integrity, not confidentiality.
Always hash the exact raw bytes, before any JSON parsing; re serialized bodies produce different bytes and break every signature.
Some providers sign body+timestamp with a specific separator, follow their exact spec, not a generic assumption.
Always compare signatures with a constant time function; naive / leaks timing information exploitable as a side channel.
Reject on missing header or mismatch with a 4xx, before parsing proceeds or any business logic runs.
Store the secret like any credential: env var or secrets manager, never hardcoded, never logged, rotatable per environment/endpoint.
Verification is necessary but not sufficient, it doesn't stop replay of a previously valid, correctly signed request (that's Lesson 4).


Part 8. Rejecting Replays.

Rejecting Replays.
A valid signature you've already seen is an attack, not a delivery, reject stale timestamps and track seen event IDs.

Tier: 4/10 Rejecting Replays Lesson handle:

Intuition.

Picture a cashier who accepts any check with a real signature on it. Looks solid, until someone photocopies a check you already cashed and hands it back to the same cashier next week. The signature is genuine. The bank's ink is genuine. And the cashier pays out twice for one transaction.

That's the gap left by lesson 3. You verify the HMAC and confirm the sender knows the shared secret, but the HMAC says nothing about when this request was made or whether you've processed it before. An attacker who intercepts one valid, signed webhook (from a compromised proxy, a leaked log file, a network capture, a malicious browser extension on a shared machine, or simply your own retry logs) can fire that exact same HTTP request at your endpoint again, tomorrow, or a hundred times a second, and your signature check will wave every copy through. This is a replay attack, and it's distinct from the delivery layer duplicates you'll handle in lesson 5. Duplicates come from your provider retrying honestly. Replays come from someone else resending on purpose. You need two different defenses because they solve two different problems, and this lesson is about the one that matters for security, not just correctness.

The fix has two independent layers, and you need both:
Timestamp freshness, reject requests whose claimed signing time is too far in the past (or future). This shrinks the window during which a captured request is useful to a replayer.
Event ID tracking, remember every event ID you've already accepted, and reject exact repeats. This closes the window entirely, for as long as your memory lasts.

Neither one alone is sufficient. Skip ahead and see why.

What's actually happening.

Why the signature alone doesn't stop replays.

An HMAC signature is a function of the payload and the secret. That's it. If the payload is byte identical, the signature is byte identical, every single time, forever. There's no clock baked into the math. So the very same signed request, headers, body, signature and all, remains "valid" a year from now, exactly as valid as the moment it was first sent. Verifying the signature only proves the payload wasn't tampered with and the sender knew the secret. It proves nothing about freshness or uniqueness.

This is why every serious webhook provider, Stripe, GitHub, Slack, Shopify, includes a timestamp in the signed payload, not just the body. The timestamp becomes part of what gets signed, so an attacker can't just swap in a fresher timestamp without breaking the signature (they don't have the secret). Typically the scheme looks like:

The header sent alongside it carries both pieces, something like. Your job as the receiver is to pull the timestamp back out, check it against your own clock, and only then verify the signature over the reconstructed timestamp.body string.

Layer 1, timestamp freshness.

The rule: compute. If it exceeds your tolerance window, a common choice is around 5 minutes, reject with 400, before you even touch the signature.

Order matters here more than it looks like it should. Check the timestamp before doing the expensive constant time HMAC comparison. Why: if you verify the signature first, you leave open a resource path where an attacker floods you with old but correctly signed payloads and forces full crypto work on every one. Timestamp check is a single subtraction and comparison, reject the cheap way first, spend the crypto only on requests that already look fresh. This also fails closed correctly: a payload with a garbled or missing timestamp should be rejected as stale, not treated as "no timestamp = no problem."

Two failure directions to catch, not just one:
Too old, the classic replay case. A request signed two hours ago showing up now.
Too far in the future, a clock skew smell, or a crafted payload trying to buy itself a long freshness runway before your window is checked again. Reject both directions.

Pick the tolerance window as a genuine tradeoff, not a default you copy paste:

There's no universally correct number, it's a judgment call balancing your infrastructure's realistic clock skew against how much replay exposure you're willing to tolerate. What's not a judgment call: you must run NTP or equivalent time sync on your receiving servers, or your own clock drift will start rejecting legitimate webhooks.
Common misconception: "A tight timestamp window makes event ID tracking unnecessary." No, a 5 minute window is still 300 seconds during which a captured request can be replayed freely, and freely means as many times as the attacker wants, not once. Timestamp checking narrows the attack window; it does not deduplicate anything inside that window. You still need layer 2.

Layer 2, event ID tracking.

Every well designed webhook payload carries a unique event ID (evt 1a2b3c, a UUID, whatever the provider mints). Layer 2 is simple to state: before processing, check whether you've already accepted this event ID. If yes, reject or no op. If no, record it and proceed.

The mechanics:
Maintain a seen events store, a database table, a Redis set, anything with fast lookups and durability across restarts. An in memory Set in your process is not durable and will forget everything on deploy; don't use it for anything beyond a local dev shortcut.
On receipt: look up the event ID. Found becomes this is a replay (or a duplicate, same mechanism, see the note below) becomes return 200 without reprocessing, or 409, depending on what you want the sender to see. Not found becomes insert the ID, then proceed to process.
The insert must happen with real concurrency safety. Two copies of the same request arriving within milliseconds of each other (a replay racing the original, or two workers picking up the same queued job) must not both slip through a "check then insert" gap. Use a unique constraint on the event ID column and let the second insert fail, or use an atomic SETNX style operation in a key value store. A naive has a race window; a unique index does not.
Retention has to be finite. You cannot keep every event ID forever, that's an unbounded table. Tie retention to something meaningful: your timestamp tolerance window (if a request can't pass the freshness check after 5 minutes anyway, you don't need to remember its ID after, say, 24 hours for safety margin) or a fixed TTL that's comfortably longer than any legitimate retry period your provider uses. A Redis key with (expire in 24 hours) is a common, simple choice. Whatever you pick, write it down, future you debugging "why did this event get silently dropped" will want to know the TTL existed.

Why you need both layers together.

Timestamp checking alone: replays inside the window are wide open, an attacker can hammer you as many times as they want as long as they act within the tolerance.

Event ID tracking alone, no timestamp check: this is subtly worse than it sounds. Without a bounded time window, you have no principled way to expire seen event records, you'd need to store every event ID forever to guarantee replay protection, since a captured request could resurface next year. That's an unbounded, ever growing store, and it's exactly the kind of thing that quietly becomes an operational fire six months in.

Together: timestamp freshness gives you a bounded, honest reason to expire the seen events store. Event ID tracking closes the gap inside that window that timestamp checking leaves open. Neither one is a substitute for the other, they cover different attack shapes, and dropping either one leaves a real hole, not a theoretical one.

Takeaway: cheap, stateless checks run first, timestamp, then signature, before you ever touch the stateful seen events store, so garbage requests get rejected before they cost you a database round trip.

Notice the order in the diagram: timestamp before signature before event ID lookup. This is a deliberate defense in depth ordering, cheapest and least stateful checks first, so a flood of junk requests gets turned away before it reaches your database at all.

The workflow (copy this).
Extract the timestamp and signature from the header, not the body. Providers put these in a header like and (naming varies) precisely so you can check freshness before parsing JSON.
Check. Reject immediately (400) on failure, both directions (too old, too far future). Do this before any crypto work.
Reconstruct the signed string exactly as the provider signed it, usually, and run your constant time HMAC verification from lesson 3 against it.
Extract the event ID from the verified payload.
Atomically check and insert the event ID into your seen events store (unique constraint or SETNX, not check then insert).
If insert fails because the ID already exists becomes this is a replay or duplicate. Return 200 (or your provider's expected ack) without reprocessing. Do not error loudly, this is expected traffic, not a bug.
If insert succeeds becomes proceed to process the event.
Set a TTL or cleanup job on the seen events store tied to a multiple of your timestamp tolerance (or your provider's documented max retry window, whichever is longer), never unbounded, never "keep forever."
Log rejections separately from successes, tagged with the reason (stale timestamp vs duplicate event id vs bad signature). You will want to tell these apart later when something looks wrong.

Produce the artifact.

Take your webhook receiver from lesson 3 (the one doing HMAC verification) and extend it with both layers. Concretely, produce:
A modified handler that, in order: pulls timestamp and signature from headers, checks freshness against a tolerance constant you define at the top of the file (make it a named constant, not a magic number buried in an if), then runs the existing signature verification against the reconstructed timestamp.body string.
A seen events store, a real one, not an in memory Set. If you don't have a database handy, use SQLite with a single table. The primary key is your atomic uniqueness guarantee, let the insert throw on collision and catch that specific error to detect a replay.
A small cleanup routine (can be a scheduled job, or a you run manually for now) that proves you thought about retention rather than letting the table grow forever.
A test harness that fires: (a) one legitimate fresh request becomes 200, processed once; (b) the exact same request replayed immediately becomes 200, but not reprocessed (prove this with a counter or log line that only increments on real processing); (c) the same request replayed with the timestamp still fresh but a fabricated new event ID becomes correctly treated as a new event, not a replay, since IDs differ (this proves your event ID check is doing real work, not accidentally deduping on payload hash); (d) a request with a timestamp from six hours ago and an otherwise valid signature becomes rejected at the timestamp check, never reaches signature verification (prove this with a log line or a mock that records whether the HMAC function was even called).

That last case (d) is the one worth actually verifying, not assuming. It's easy to write a timestamp check that "looks" like it runs first in the code but doesn't actually short circuit before the expensive path. Prove it with evidence, not code reading.

Pitfalls.
Checking the signature before the timestamp. Reverses the cheap check first ordering and opens a resource exhaustion path where attackers force full crypto work with stale, pre captured payloads.
Using check then insert instead of an atomic insert for event IDs. A SELECT followed by an INSERT has a race window. Two near simultaneous requests (a real replay attempt, or just two workers) can both pass the SELECT before either INSERT lands. Use a unique constraint or an atomic primitive.
Storing seen event IDs in process memory. They vanish on every deploy, crash, or restart, exactly when you need them most, since restarts are also when queued retries tend to surge.
No TTL / retention policy at all. The seen events table becomes an unbounded, ever growing liability. Decide the retention rule up front and write it down.
Deriving your own "uniqueness" key from a hash of the payload instead of using the provider's event ID. If the provider legitimately resends the same logical event with a slightly different envelope (rare, but happens with some retry implementations), a payload hash key silently breaks. Trust the provider's ID field; that's what it's for.
A tolerance window so loose it defeats the point (multi hour, "just in case"). If your infrastructure has that much realistic clock skew, fix the clock skew, don't launder it through the tolerance window.
Conflating replay rejection with error responses. A replayed or duplicate event is expected, not exceptional. Returning a 500, alerting on call, or logging it as an error will train your team to ignore real duplicate storm signals, and worse, may cause your provider to interpret the "error" as delivery failure and retry again, generating more of the very "duplicates" you were trying to suppress.
Forgetting the future skew direction. Teams reflexively check "is this too old" and forget "is this suspiciously far in the future," which is just as valid a rejection case and can indicate a forged timestamp.

Terms used.
Replay attack, resending a previously valid, correctly signed request to trick a receiver into processing it again, without needing to break the signature.
Timestamp freshness / tolerance window, the maximum allowed difference between the current time and a request's claimed signing time before it's rejected as stale.
Clock skew, the natural drift between two systems' clocks; a source of false positive rejections if your tolerance window is too tight or your servers aren't time synced.
Event ID, a unique identifier the provider assigns to each logical event, used as the dedup key (distinct from the HTTP request itself, which could theoretically be resent verbatim).
Seen events store, the durable, queryable record of event IDs you've already accepted, used to detect replays and duplicates.
Idempotency key, a closely related concept from lesson 5; the event ID often serves as the idempotency key, but idempotency is about safe reprocessing of downstream side effects, while replay rejection here is about refusing to process at all.
Constant time comparison, comparing two strings (like signatures) in a way that takes the same amount of time regardless of where they first differ, preventing timing based signature guessing attacks. Covered fully in lesson 3; still relevant here because it's the step you must not let attackers force repeatedly with stale payloads.

Going deeper.

The timestamp plus signature pattern  described here mirrors the shape used by major providers' documented webhook security guides, read your specific provider's docs for their exact header names and tolerance defaults rather than assuming the numbers in this lesson, since providers vary and sometimes change their defaults.

Also worth exploring once this lesson is solid: nonce based replay protection (used more in API signing contexts than webhooks) as an alternative to timestamp+ID that some systems use instead; and how idempotency keys in outbound API design (the flip side, you calling someone else's API safely) borrow the exact same "seen it before, atomic check and insert" pattern you just built here. That symmetry is worth noticing: replay rejection as a receiver and idempotent request design as a caller are the same primitive pointed in opposite directions.

Check yourself.
Why doesn't a valid HMAC signature alone prove a request isn't a replay?
You set your timestamp tolerance window to 24 hours "to be safe." What did you actually lose by doing that?
Why must the event ID check and insert be atomic rather than a SELECT followed by an INSERT?
If you have event ID tracking with a durable store, do you still need the timestamp check? Why?
Why check the timestamp before verifying the signature, rather than the other way around?

Answers
An HMAC signature is a deterministic function of the payload and secret only, it contains no notion of time or "have I seen this before." A byte identical request produces a byte identical, forever valid signature, so replaying the exact same signed request passes verification every time.
You gutted the entire purpose of the tolerance window. A 24 hour window means a captured request stays replayable for a full day, and it also forces your seen events retention to be at least that long just to stay consistent, you got almost none of the security benefit while keeping most of the storage cost.
Two near simultaneous requests for the same event ID can both pass a SELECT check before either INSERT completes, letting both through. An atomic operation (unique constraint, SETNX) makes the check and claim a single indivisible step so only one can win.
Yes. Without a timestamp check, you have no principled, safe way to expire the seen events store, a captured request could resurface a year later, so you'd need to retain every event ID forever to stay protected. The timestamp check is what lets you bound retention.
Timestamp checking is cheap (a subtraction and comparison) and stateless. Signature verification is comparatively expensive constant time crypto. Checking timestamp first rejects stale garbage before spending crypto cycles on it, closing off a resource exhaustion angle where attackers flood you with old, correctly signed payloads.

TL;DR.
A valid HMAC signature only proves integrity and sender knowledge, it has no concept of time or repetition, so it does not stop replays on its own.
Layer 1: check the timestamp embedded in the signed payload against a tolerance window (both too old and too future), before doing any signature crypto.
Layer 2: track seen event IDs in a durable store with atomic check and insert (unique constraint or SETNX), and reject/no op on repeats.
Order matters: timestamp check becomes signature verification becomes event ID check, cheapest and stateless first.
Retention on the seen events store must be finite, tied to your tolerance window or provider's max retry period, never unbounded.
Timestamp checking alone leaves the whole tolerance window open to unlimited replays; event ID tracking alone forces unbounded storage. You need both.
Treat rejected replays/duplicates as expected traffic (200/409, quiet log), not as errors, don't let them trigger alerts or retries.
This lesson is about rejecting malicious or leaked request replays; lesson 5 covers the related but distinct problem of honest at least once delivery duplicates.


Part 9. Handling Duplicates.

Handling Duplicates.
At least once delivery guarantees duplicates; dedupe on event ID and make downstream writes idempotent.

Tier: 5/10 Handling Duplicates Lesson handle:

Intuition.

You already rejected replays in the last lesson, an attacker resending a captured, signed request. This lesson is about something different and much more common: the provider itself sending you the same legitimate event more than once, on purpose, because that's the deal you signed up for.

Think of it like a certified letter. The postal carrier doesn't consider their job done just because they dropped it in your mailbox once, if they don't get a signature back, they try again tomorrow. From their side, "did you get it?" is answered by your acknowledgment, not by their delivery attempt. If the acknowledgment gets lost, they'll assume it failed and send it again. You might end up with two identical letters in your hand. The letter itself isn't fraudulent, it's the same message, delivered twice, because confirmation of receipt is unreliable over any network.

That's at least once delivery. Every serious webhook provider (Stripe, GitHub, Shopify, Twilio) picks it deliberately, because the alternative, at most once, "send it and forget it", silently loses events whenever a request times out, a server restarts mid processing, or a network blip eats the response. Losing a payment.succeeded event is a business incident. Processing it twice, if you're not ready for it, is merely annoying. So providers optimize for the failure mode you can defend against.

Your job as a consumer isn't to stop duplicates from arriving, you can't, and you shouldn't want to, because trying would mean risking dropped events instead. Your job is to make duplicates harmless. That's two separable problems: detecting that you've seen an event before (dedupe), and making it safe even if detection fails (idempotency). Most tutorials only teach the first and quietly assume the second, which is how "deduped" systems still double charge customers.

What's actually happening.

Why at least once is the default, not a bug. A provider fires a webhook, waits for your response, and has to make a decision under uncertainty: your server got the request and its 200 response got lost on the way back; or your server crashed before doing anything; or your server did the work but died before responding; or the request never arrived at all. From the provider's vantage point, all four look identical, a request that didn't complete cleanly. The only safe assumption is "maybe it didn't happen," and the only safe action is "retry." A provider that assumed the opposite, "no response probably means it worked", would silently drop events on every transient network hiccup, which is worse for basically every downstream system than getting an occasional duplicate.

The retry surface is bigger than you think. Duplicates don't only come from your endpoint timing out. Common sources:
Your process returns 200, but the connection drops before the provider reads the response (classic TCP RST during deploys).
Your load balancer routes the request to an instance that's mid restart; it never reaches your handler, provider retries.
The provider's own delivery worker crashes after sending but before recording "delivered," and its supervisor redelivers on restart.
A human clicks "resend this event" in the provider's dashboard, same event ID, brand new HTTP request.
You subscribed to overlapping event types (e.g., both charge.succeeded and a broader wildcard) and the same underlying charge triggers two deliveries with two different event IDs but the same business meaning, this one dedup by event ID won't catch, and it's worth knowing the limit of your defense.

Event ID vs. business key. Every well designed webhook payload carries a unique event ID (Stripe calls it id, e.g. evt 1N.; GitHub uses a header). This ID identifies the delivery attempt's underlying event, not the HTTP request, redeliveries of the same event carry the same ID. That's your dedup key. It is not the same as a business key like charge id or order id: one business object can legitimately generate many distinct events over its lifetime (charge.created, then charge.succeeded, then charge.refunded), each with its own event ID. Dedupe on the event ID, never on the business ID, deduping on the business ID would make you drop legitimate follow on events.

Detection: a seen set with a race condition baked in. The obvious approach, "check if I've seen this ID, if not process it, then mark it seen", has a gap between the check and the mark. Two copies of the same webhook arriving concurrently (which happens more than you'd expect, since providers sometimes fire a retry before the timeout on the first attempt has even elapsed) can both pass the check before either has recorded the ID. This is a textbook check then act race. The fix is to make "record that I've seen this ID" and "claim the right to process it" the same atomic operation, an insert with a unique constraint on event ID, or an atomic SETNX style claim in a cache, so that only one of the two concurrent copies wins the claim, and the other one can safely no op.

Idempotency: the real safety net. Dedup tables catch the common case, but they're not infallible, they can be evicted (if you use a TTL cache instead of a permanent record), they can be bypassed if your dedup check itself fails open, and they don't help at all with the "different event ID, same business effect" case from a wildcard subscription. The layer that actually makes duplicates harmless regardless of whether dedup caught them is designing your downstream writes to be idempotent: applying the same operation twice produces the same result as applying it once. "Increment balance by $10" is not idempotent, run it twice and you've credited $20. "Set balance to $110" is idempotent in isolation, but it's the wrong tool if events can arrive out of order. The tool that actually works for money shaped operations is an idempotency key on the write itself: "insert this ledger entry with ID evt 1N. if it doesn't already exist." That's a unique constraint doing the same job as the dedup table, but now it's enforced at the point of consequence, even if two workers both think they're processing this event for the first time, only one insert wins.

Ordering makes this worse, not just duplicates. At least once delivery is usually also not strictly ordered, retries can leapfrog fresh deliveries, and providers generally warn you not to assume events arrive in the sequence they were generated. So charge.refunded can physically arrive before charge.succeeded for the same charge. If your idempotent write is "set status to whatever this event says," an out of order duplicate can regress state. The robust pattern is to make writes conditional on the event's own timestamp or a monotonic sequence field the provider supplies, not just conditional on "have I seen this exact event ID", dedupe protects against redelivery of the same event; a sequence check protects against stale events overwriting fresher ones.

Takeaway: dedup and idempotency are two separate checkpoints, either one alone leaves a gap the other closes.

Two layers, one discipline. Notice the diagram has two gates, not one: the dedup store (cheap, fast, catches the vast majority of redeliveries early) and the idempotent write itself (the actual safety net, slower to check but authoritative). Treat the dedup store as an optimization that lets you skip work, and the idempotent write as the thing you'd trust even if the dedup store were deleted tomorrow. If you only build the first, a bug in the dedup logic, a bad TTL, a race, a deploy that clears a cache, turns directly into double processed events with nothing to catch them.
Common misconception: "I return 200, so the provider won't retry, so I don't need to worry about duplicates." Providers retry on anything that isn't a clean success signal received in time, including your 200 arriving late, arriving truncated, or arriving after the provider's own timeout window closed even though your server did finish the work. You do not control the network between you and the provider. Assume duplicates will happen regardless of how reliably you think you respond.

The workflow (copy this).
Extract the event ID from the payload (not the HTTP request). Use the field the provider designates as globally unique per event, read their docs, don't assume it's called id. This must survive redelivery unchanged; a request ID or trace ID generated per HTTP call is the wrong field.
Atomically claim the event ID before doing any work. Insert into a processed events table with a unique constraint on event ID (or the provider + event ID pair, if you consume from multiple providers) inside the same transaction, or ahead of, your business write. If the insert fails on a duplicate key violation, you've lost the race to an earlier copy: stop, return 200, done.
Make every downstream write idempotent on the event ID, independent of step 2. For ledger/state changing writes, use (or your database's equivalent) rather than relying solely on the claim table, belt and suspenders, since the claim and the write should ideally be the same atomic transaction.
Never use "increment" or "add" semantics for values a duplicate could double apply. Prefer "insert a row representing this event's effect" (append only ledger) over "mutate a running total in place." If you must mutate a total, derive it by summing the append only rows, not by incrementing in the handler.
Add a sequence or timestamp check for order sensitive state. Before overwriting a status field, compare the incoming event's sequence number/timestamp to the last applied one for that business object; skip if the incoming event is stale.
Set a retention policy on the dedup store, and document it. Providers retry for a bounded window (commonly days, not months) before giving up, check your specific provider's documented retry budget. Keep dedup records for at least that long, ideally longer, since it's cheap and the failure mode of expiring too early is silent double processing.
Log every duplicate you catch, with the event ID and which gate caught it. This is your evidence that the system is working, and your early warning signal if duplicate volume suddenly spikes (which usually means the provider or your endpoint is having a bad day).

Produce the artifact.

Take your webhook handler from Lessons 2 4 (parses the payload, verifies the signature, checks the timestamp/replay window) and add the dedup + idempotency layer.

Verify it does what it claims:
Send the same payload (same event ID) to your endpoint twice in a row. Confirm the ledger has exactly one row, not two.
Send two copies concurrently (fire both requests near simultaneously, e.g. with two parallel curl processes). Confirm you still end up with exactly one ledger row, this is the test that actually exercises the race, not just sequential dedup.
Send an older timestamped status event after a newer one has already been applied. Confirm the account status doesn't regress.
Check your logs: duplicates should show up as logged no ops, not as silent successes indistinguishable from first time processing.

Pitfalls.
Deduping on a business ID instead of the event ID. Blocks legitimate follow on events for the same object (e.g. a second, different event about the same order) because you conflated "same object" with "same event."
Check then act dedup instead of atomic claim. SELECT to check, then INSERT if not found, as two separate steps, the classic race that lets concurrent duplicates both slip through.
Relying only on the dedup table, with no idempotent write underneath. Any gap in the dedup layer (TTL eviction, a bug, a migration that clears the table) becomes an unguarded double write with nothing left to catch it.
Using increment/decrement operations on values a duplicate could double apply. "Add $10 to balance" run twice is $20; there's no way to make an increment idempotent after the fact, you have to change the operation shape, not add a check around it.
No TTL policy on the dedup store, or one that's shorter than the provider's actual retry window. Look up your specific provider's documented redelivery budget rather than guessing, expiring dedup records early silently reopens the door to double processing on legitimate late retries.
Assuming order. Applying every incoming event's fields directly ("set status to X") without checking it's newer than what's already stored, so a late arriving stale duplicate or an out of order retry can regress state.
Dedup keyed per consumer instance instead of globally. A dedup check backed by in memory state on a single server silently stops working the moment you run more than one instance, or the instance restarts, this must live in shared, durable storage (a database or shared cache), not process memory.
Treating "not in my dedup table" as proof it's a first delivery. It's proof you haven't recorded it yet, which is why the claim and the write need to be atomic, not "check, then trust."

Terms used.
At least once delivery, a delivery guarantee where the sender retries until it gets confirmation, meaning the receiver may get the same event more than once but should never get zero.
At most once delivery, the opposite guarantee: sent once, no retry, meaning the receiver might get zero deliveries but never a duplicate. Rarely chosen for webhooks because silent loss is worse than an occasional duplicate.
Event ID, a unique identifier assigned by the provider to a specific event, stable across redeliveries of that same event; the correct key for dedup.
Idempotent operation, an operation where applying it multiple times has the same effect as applying it once.
Idempotency key, a value (typically the event ID) used to make a write idempotent, usually via a unique constraint or conditional insert.
Dedup store / seen set, durable, shared storage recording which event IDs have already been processed, checked before doing work.
Check then act race, a bug pattern where checking a condition and acting on it are separate, non atomic steps, allowing concurrent operations to both pass the check.
Append only ledger, a data model where state changes are recorded as new rows representing discrete events, rather than mutating a running value in place; naturally resistant to double application bugs.
Out of order delivery, when events arrive in a different sequence than they occurred, common under at least once delivery because retries and fresh deliveries race independently.

Going deeper.
Read your specific webhook provider's documentation on delivery guarantees and retry windows (Stripe, GitHub, Shopify, and Twilio all publish this), the exact retry budget and event ID field name vary and directly determine your dedup TTL and extraction logic.
Look up "idempotency keys" as a concept beyond webhooks, the same pattern secures any retried write, including your own outbound API calls to third parties (this connects forward to Lesson 7, where you become the one making at least once promises).
Research the "outbox pattern" if you want the claim and write transaction in this lesson to also reliably trigger further downstream side effects (like publishing to your own internal queue) without a separate consistency gap.

Check yourself.

Questions
Why do most serious webhook providers choose at least once delivery instead of at most once, given that at least once guarantees you'll eventually receive duplicates?
What's the difference between an event ID and a business ID (like an order ID), and why does deduping on the wrong one break things?
Why is "check if seen, then mark as seen" as two separate steps insufficient for correct dedup, even though it looks correct for a single request?
Why isn't a dedup table alone considered a complete solution, what does idempotent write design protect against that dedup alone doesn't?
Why can "increment balance by $10" never be made safe for duplicates just by adding a check, while "insert ledger row with event ID X" can be?

Answers
Because the alternative failure mode, silently losing events on any transient network issue, server restart, or timeout, is worse for almost every downstream system than occasionally having to handle a duplicate. Providers can't distinguish "you didn't get it" from "you got it but I didn't hear back," so they default to retrying, which trades away exactly once for never lost.
The event ID identifies one specific event occurrence and stays the same only across redeliveries of that same event; the business ID identifies an object that can generate many different legitimate events over its lifetime. Deduping on the business ID would cause you to drop real, distinct events (like refund after charge) because they share a business ID.
Because the check and the mark aren't atomic, two concurrent copies of the same duplicate can both run the check before either has recorded the mark, so both pass and both get processed. Only making the claim itself atomic (e.g., a unique constraint insert) closes the gap.
A dedup table is durable storage bookkeeping that can be evicted, buggy, or bypassed (e.g., a TTL that expires before the provider's actual retry window ends, or a schema migration that clears it), and it can't catch semantically duplicate events that arrive under different event IDs. An idempotent write is enforced at the point of consequence, so even if the dedup layer fails, the write itself can't double apply.
Because "increment by $10" is a relative operation, its effect literally depends on how many times it runs, so no amount of "have I seen this before" checking after the fact changes that running it twice equals +$20. "Insert row with ID X" is an absolute, keyed operation, a unique constraint makes the second attempt a guaranteed no op regardless of timing, because the operation's shape itself doesn't stack.

TL;DR.
At least once delivery is a deliberate provider choice: losing events is worse than duplicating them, so expect duplicates as normal, not exceptional.
Dedupe on the event ID (stable across redeliveries), never on a business ID (which legitimately repeats across distinct events).
"Check if seen, then mark seen" as two steps races under concurrent duplicates, use an atomic claim (unique constraint insert, or equivalent).
A dedup store is an optimization; an idempotent downstream write is the real safety net, build both, don't rely on either alone.
Never use increment/decrement style writes for values a duplicate could double apply; prefer keyed inserts or append only ledger rows.
At least once delivery is usually also not strictly ordered, guard state transitions with a timestamp/sequence check, not just an event ID check.
Dedup state must live in shared, durable storage, not per instance memory, it has to survive restarts and work across multiple running instances.
Set your dedup retention TTL to at least the provider's documented retry window, and log every duplicate you catch as evidence the system is working.


Part 10. Fast Ack Async Processing.

Fast Ack, Async Processing.
Answer the provider in milliseconds, do the real work later, because the HTTP response and the business logic are not the same commitment.

Tier: 6/10 Fast Ack, Async Work Lesson handle:

Intuition.

Picture a restaurant host stand. A guest walks in, that's your webhook POST. If the host insists on personally cooking the guest's meal before saying "welcome, I've got you," the line backs up out the door. Everyone waits behind whoever's order is slowest. What a good host does instead: write the name down, say "you're on the list," and walk it back to the kitchen. The guest got their acknowledgment in two seconds. The cooking happens on its own timeline.

Your webhook endpoint is the host stand, not the kitchen. By lesson 5 you can verify a signature, reject replays, and dedupe by event ID, but everything you did was still inside the HTTP request handler, blocking the response. That was fine for learning. It is not fine in production, and the reason isn't about your code being slow, it's about a much darker force under your control by only one lever: the provider's retry and timeout policy.

What's actually happening.

Every webhook provider sets a timeout on the delivery request, commonly somewhere in the single digit seconds, though the exact number varies by provider and isn't something you should hardcode assumptions around. If your endpoint hasn't responded by then, the provider treats the delivery as failed, closes the connection, and, because providers commit to at least once delivery, retries it. Now you have two problems stacked on one root cause:
Your handler is slow, so the provider times out and disconnects before you can send 200.
The provider retries, so the same event lands on you again while your first attempt might still be running, you didn't fail, you just weren't done, but from the provider's perspective a timeout looks identical to a crash.

The fix is a strict separation of concerns: the HTTP handler's only job is to authenticate the request (signature, timestamp, dedupe check from lesson 4 5) and durably record that the event arrived. Nothing else. The instant that record is safely written, you return 200, before a single line of your actual business logic (charging a card, provisioning a resource, sending a notification, updating a downstream system) has executed. A separate process, decoupled from the HTTP request/response cycle entirely, picks the event up off that durable record and does the real work on its own schedule.

This is the classic "fast ack" pattern, and it splits your webhook consumer into two halves with very different jobs and very different failure tolerances:

Notice the idempotency concern shows up twice, at two different layers, for two different reasons. Lesson 5 covered deduping the delivery, a provider re POSTing an event you already have a row for. This lesson introduces a second, easily missed idempotency boundary: deduping the processing, a queue redelivering a message to a worker, or two worker instances racing to claim the same row. You need both. Fixing one doesn't fix the other.

Why does the queue redeliver at all, if you already wrote the row durably? Because the hand off from "row exists" to "row is fully processed" is itself not atomic unless you design it to be. A worker can pick up a job, start executing your business logic, crash halfway through, and never mark the job done. Something has to notice that and try again, which means your worker side processing needs to be idempotent too, exactly like the provider side delivery needed to be idempotent in lesson 5. You're applying the same principle at a second layer.

There's a second consequence of decoupling ingest from processing that's easy to gloss over: you lose ordering guarantees you never actually had, but now you can see it. When everything happened synchronously in the request handler, events that arrived close together tended to get processed in roughly the order they arrived, purely by accident of network timing, HTTP requests from the same source, over the same connection pool, often complete in submission order. The moment you fan work out to a queue with multiple workers, that accidental ordering evaporates. Worker A might finish event number 2 before worker B finishes event number 1, especially if number 1 does more work. The provider itself may not guarantee ordering across retries, a redelivered event number 1 can physically arrive after event number 3's first delivery. Async processing doesn't cause this problem so much as it makes visible a problem that was always latent in at least once delivery. If your business logic ever assumed "these arrive in order," this is where that assumption breaks loudly instead of quietly.

The 200 is a receipt for "I have it durably," not a receipt for "I did it", those are two separate promises made at two separate times.
Common misconception: "I returned 200, so I'm safe from retries, I can do the real work now and the provider won't bother me again." The 200 only stops provider retries. It does nothing about your own infrastructure retrying the job, a worker crash, a queue redelivery, an at least once message broker doing exactly what it promises to do. Fast ack doesn't eliminate retries; it moves them from the provider's clock (seconds, opaque to you) to your own clock (as long as you need, fully visible and controllable by you). You still need idempotent processing on the worker side. The provider's retry problem and your queue's retry problem are two separate problems that happen to look similar.

The workflow (copy this).
In the HTTP handler, verify and persist, nothing else. Signature check, timestamp/replay check, dedupe on event ID check (all from lessons 3 5), then a single write of the raw event to durable storage with a status column (pending, processing, done, failed). This write must complete before you touch anything downstream.
Return 200 the instant that write is confirmed. Not before, an unconfirmed write means you told the provider "got it" about something you might not actually have if your process crashes a moment later. Not meaningfully after, either, every extra millisecond in the handler eats into the provider's timeout budget.
Hand off to a queue or a polling worker, decoupled from the request. This can be as heavy as a message broker (SQS, RabbitMQ, Kafka) or as light as a background job puller that polls the pending rows in your own database on an interval, the mechanism matters far less than the decoupling. The handler must not wait on this step.
Worker claims a job atomically. "Atomically" is the operative word: if two workers can both read and both start processing, you've built a race condition into your own architecture. Use a claim pattern your storage actually supports, an atomic in a relational database, a visibility timeout in a queue like SQS, a consumer group in Kafka. Whatever you pick, verify it guarantees single claim semantics, don't assume it.
Worker does the business logic idempotently. Same discipline as lesson 5's downstream writes: upserts, not blind inserts; conditional updates keyed on state, not "set X"; check then skip where a duplicate processing attempt should genuinely be a no op.
Worker marks the job done, or lets it fail loudly. On success, flip the status. On failure, do not silently retry forever inside the worker itself, that's a job for the retry budget machinery in lesson 8. For now, just make sure failure is visible: log it, mark the row failed, don't swallow the exception and mark it done anyway.
Design every step assuming out of order arrival. Don't let your processing logic depend on "event N always arrives before event N+1." If your business logic needs a strict sequence (e.g., "can't apply a refund before the original charge exists"), that ordering has to be enforced explicitly, by checking the referenced state exists, or by re queuing an event that arrived too early, not assumed from delivery order.

Produce the artifact.

Build the two stage pipeline for a single event type (pick something concrete: order.created). You want three pieces, kept genuinely separate:

Ingest handler, accepts the POST, does lesson 3 5's checks, writes one row to an events table (columns roughly: id, event id, payload, status, received at), returns 200. Time this handler under load, it should stay in the low milliseconds even if you artificially slow down the "processing" step elsewhere. That's the proof the decoupling actually worked.

Worker, a separate process (a different script, a cron triggered function, a queue consumer, your choice) that:
claims one pending row atomically,
sleeps for a few seconds to simulate real work (so you can see the decoupling, the handler already returned long before this finishes),
writes the "business effect" somewhere observable (append to a log file, write to a second table, anything you can inspect),
marks the row done.

Chaos test, write a small script that fires the same event at your ingest handler twice in quick succession (simulating a provider retry), and fires two worker instances against the same pending row at once (simulating a queue redelivery race). Verify:
the business effect happened exactly once, not twice,
both ingest calls got 200,
only one worker actually did the work; the other either found nothing to claim or found the row already processing/done.

If your chaos test shows the effect happening twice, you've found exactly the layer two idempotency gap this lesson is about, go fix the claim step or the business logic upsert, not the ingest handler (which is likely already correct from lesson 5).

Pitfalls.
Doing "just one quick thing" synchronously. "I'll just validate against the database before acking" or "I'll just send one notification inline" is how fast ack erodes back into slow ack. Any I/O beyond the durable write belongs in the worker, no exceptions, no matter how quick it seems today, today's quick call is tomorrow's flaky third party API with a five second timeout.
Treating the queue hand off as reliable by default. If your process crashes between "wrote the row" and "enqueued the job," and your queueing step isn't itself transactional with the write (or isn't recoverable via a poller that just scans for pending rows), that event is stuck forever with no one told. Prefer polling your own durable store over a separate enqueue step when you can, it collapses this failure mode because "pending in the table" is the queue.
Assuming a "claim" is atomic when it isn't. A SELECT followed by an UPDATE in two separate statements is not atomic, two workers can both SELECT the same pending row before either UPDATEs it. Use a single atomic claim statement, or a broker feature (visibility timeout, consumer group) built for exactly this.
Silently marking failed work as done. If the worker's business logic throws and you catch the exception just to avoid a scary log line, you've converted a recoverable failure into silent data loss, the event is gone, nothing will ever retry it, and you won't know until a customer complains.
Forgetting the effect of your own worker crashing mid job. If a worker claims a job  and then the process dies, that row is stuck in limbo forever unless something times out processing rows back to pending after a while. This is the same "visibility timeout" concept queues implement natively, if you're rolling your own, you need the equivalent.
Assuming decoupling fixes ordering. It doesn't, it removes the accidental ordering you had by luck. If your business logic secretly depended on arrival order, async processing is where that bug surfaces, usually under load, usually in production, rarely in your happy path test.
Sizing the worker pool without a plan for backpressure. If events arrive faster than workers can drain them, pending rows pile up. That's not itself a bug, bounded, monitored queueing is fine, but an unbounded, unmonitored pile is how you find out about a problem three days after it started instead of three minutes after.

Terms used.
Fast ack, returning a success response (200) to the caller as soon as the minimum durable commitment is made, before the real work is done.
Durable store, storage (a database, a persistent queue) whose writes survive a process crash; the opposite of an in memory queue that vanishes on restart.
Worker, a process separate from the HTTP request handler that picks up recorded work and executes it, on its own schedule.
Claim (atomic claim), a single indivisible operation that marks a job as "being worked on" such that no two workers can claim the same job simultaneously.
Visibility timeout, a queue mechanism (notably in SQS style systems) that hides a message from other consumers for a window after it's claimed, then makes it visible again if the claiming worker never confirms completion, protects against a crashed worker losing a job silently.
Out of order arrival, when events reach the worker (or even the ingest handler, via retries) in a different sequence than the provider originally sent them.
Backpressure, the condition where incoming work outpaces processing capacity, causing a queue to grow; a system property to monitor, not necessarily to eliminate.
Idempotent processing, worker side logic where executing the same job twice produces the same end state as executing it once, distinct from delivery side dedupe covered in lesson 5.

Going deeper.
Compare a database row as queue design (poll your own events table for pending rows) against a dedicated message broker (SQS, RabbitMQ, Kafka). The row based approach is simpler to reason about and keeps the write and the "queue" transactionally consistent by construction; a dedicated broker gives you built in visibility timeouts, dead letter routing, and horizontal scaling of consumers, at the cost of another moving piece and another thing that can be down. Neither is universally right, the tradeoff is complexity now versus scaling headroom later.
Look at how outbox pattern designs solve the "wrote the row but crashed before enqueueing" gap by making the write itself the source of truth a poller scans, rather than treating the enqueue as a second, separately failable step.
Lesson 8 (Retry Budgets and Backoff) picks up exactly where this lesson's "worker fails loudly" step leaves off, what to do with a job that keeps failing instead of just logging it once and moving on.

Check yourself.

Q1: Your ingest handler returns 200 the moment it writes the event row. A user reports their order confirmation email never arrived, even though the event shows up in your events table with. Where do you look first, and why is it not a webhook verification bug?

You look in the worker's business logic, not the ingest layer. proves the worker ran and marked completion, the failure is downstream of that, inside whatever step sends the email (maybe it silently swallowed an exception, maybe it's a separate un idempotent side effect that got skipped on a retry). The ingest handler's job, verify, persist, ack, is already proven correct by the row existing with a terminal status.

Q2: Why doesn't returning 200 to the provider protect you from processing the same event twice?

The 200 only stops the provider from retrying that delivery. It says nothing about your own infrastructure: a queue redelivering a message after a visibility timeout, two worker processes racing to claim the same row, or your own poller running twice. Those are a second, independent source of duplicates that fast ack doesn't touch, you need idempotent processing on the worker side in addition to delivery dedupe on the ingest side.

Q3: A followed by an in your worker, two separate statements. What's wrong with this as a claim mechanism, and what's the fix?

It's not atomic: two worker instances can both run the SELECT and get the same row before either has run the UPDATE. Both then proceed to process it. The fix is a single atomic statement, e.g., (or the equivalent claim primitive your queue/broker provides), so exactly one worker can win the claim.

Q4: Why can moving to async processing make out of order event arrival a problem, when it wasn't visible before?

Synchronous, in request processing tended to preserve rough arrival order by accident of network/connection timing. Once work fans out across multiple independent workers pulling from a queue, that accidental ordering disappears, a worker handling a smaller job can finish after one handling a larger job that arrived earlier. The provider's own retries can also reorder deliveries. Async processing doesn't introduce out of order risk; at least once delivery always had it, async processing just removes the lucky ordering that was masking it.

Q5: Your worker crashes immediately after claiming a job (row now stuck at ) but before finishing it. What happens to that event, and what do you need in your design to prevent it from being lost forever?

Without a mechanism to notice, nothing happens, the row sits at processing indefinitely and is never retried, because nothing is watching for stuck jobs. You need the equivalent of a visibility timeout: a process that periodically finds rows stuck in processing past some threshold and resets them to pending (or routes them to a failure path) so another worker attempt can pick them up.

TL;DR.
The HTTP handler's only job is: verify, persist durably, return 200, in milliseconds, before any real business logic runs.
The 200 only silences the provider's retries. Your own queue, broker, or poller can still redeliver, worker side processing must be idempotent independently of delivery side dedupe (lesson 5).
Decoupling means two separate idempotency boundaries to defend: duplicate deliveries (event ID, lesson 5) and duplicate processing (job claims, this lesson).
A "claim" must be a single atomic operation, separate read then write claim logic is a race condition waiting to happen.
Async fan out removes accidental ordering you never actually had a guarantee on, don't let business logic assume events arrive in send order.
A crashed worker mid job needs a visibility timeout style recovery path, or that job is silently lost forever.
Failures in the worker should be visible (logged, marked failed), never caught and marked done just to keep the log quiet.
Retrying failed jobs indefinitely inside the worker is the wrong layer for that policy, bounded retry/backoff is lesson 8's job.


Part 11. Becoming A Provider.

Becoming a Provider.
You've spent six lessons defending an endpoint. Now you have to be the thing that attacks other people's endpoints.

Tier: 7/10 Becoming a Provider Lesson handle:

Intuition.

Every lesson so far put you on defense. Something happened to you, a payment cleared, a signature arrived, a duplicate showed up, and your job was to survive it: verify it, dedupe it, ack it fast, process it safely. That's the consumer's whole job: react correctly to an untrusted POST.

Now flip the board. Something happens in your system, a user was created, an invoice was paid, a task was completed, and some other company's software needs to know about it, right now, without polling you every ten seconds. You are about to become the unreliable actor that lessons 2 through 6 were built to defend against. Every guarantee you demanded as a consumer, "give me a signature I can check," "give me an event ID I can dedupe on," "retry if I'm down", you now have to supply, to subscribers you've never met, running infrastructure you don't control, at reliability you can't verify.

The intuition that makes this tractable: a webhook provider is not a single POST call bolted onto your app. It's a small pub/sub system where "subscribe" means "give me a URL and I'll fetch a secret," and "publish" means "durably record that this happened, then try, and keep trying, to tell everyone who asked." The moment you think of it as "I'll just POST to their URL when the event happens," you've built something that loses events the first time a subscriber's server is down for thirty seconds. This lesson is about building the version that doesn't.

What's actually happening.

There are three things a provider has to model that a naive implementation skips, and all three exist because the internet is unreliable and subscribers are strangers.

1. Subscriptions are data, not config. A consumer webhook you built in earlier lessons had one endpoint, one secret, hardcoded. A provider has an arbitrary number of subscribers, each wanting a different subset of events, each needing their own secret, each able to appear or disappear at any time. That means a subscriptions table: who, which event types, which URL, which secret, active or not. This is the part people skip when they hardcode "POST to the customer's webhook URL" from a config file, it works for one customer and collapses the moment you have ten.

2. "At least once" is a promise you have to engineer, not a default. If you just call the subscriber's URL synchronously when the event fires and don't do anything if that call fails, you have built at most once delivery, exactly the opposite of what every consumer side lesson taught you to expect. At least once means: the event is durably persisted before you attempt delivery, the attempt is tracked as its own record, and a failed attempt doesn't mean the event is lost, it means it goes back into a retry path (which you'll build properly in Lesson 8). Getting this backwards, attempt first, persist never, is the single most common mistake in home grown webhook providers, and it's invisible in testing because your own dev server never goes down mid request.

3. You are now responsible for a secret per relationship, not per system. As a consumer you had one shared secret with one provider. As a provider, each subscriber needs their own secret, because subscribers don't trust each other and a leaked secret at Subscriber A should not let anyone forge events to Subscriber B. That secret has to be generated with real entropy, shown to the subscriber exactly once (or rotatable via API), and used to HMAC sign every delivery to that subscriber specifically, the same construction you verified as a consumer, just now you're the one computing it.

Put together, the shape of a provider is: event happens becomes event is durably recorded becomes matching subscriptions are looked up becomes a delivery is queued per subscription becomes a worker signs and POSTs each delivery becomes the worker records the outcome. Every arrow in that sentence is a place things can fail, and the design has to survive failure at each one without losing the event.

The event is safe the instant it's written to durable storage, everything after that is just retryable delivery attempts, not the event's only chance to survive.

The other shape worth internalizing is the data model itself, because "subscription" and "event" and "delivery" are three different lifetimes and people conflate them.

An event is one thing that happened; a delivery is one subscriber's attempt to receive it, one event can spawn many deliveries, and each delivery has its own independent retry history.

A subtlety worth naming: the subscription holds the secret and the URL, but the delivery is what actually gets retried, times out, or dead letters. If you conflate "event" and "delivery" into one row, you can't tell the difference between "this event failed for everyone" and "this event failed for one flaky subscriber while nine others got it fine", and that distinction is exactly what your on call engineer needs at 2am.
Common misconception: "At least once delivery" means you retry until it works. It actually means the event is recorded durably before delivery is attempted at all, retries are a consequence of that durability, not the mechanism that creates it. If you retry a delivery that was never durably persisted in the first place, a crash between "event happened" and "first delivery attempt" loses the event forever, retries or not.

The workflow (copy this).

This is the sequence for standing up a minimal but correct provider. It assumes you already have an application that produces domain events (a user signed up, an order shipped), the work here is turning those into reliable outbound webhooks.
Model subscriptions as first class data. A subscriptions table with: subscriber identity, target URL, list of subscribed event types, a signing secret, and a status (active / disabled). Provide an API or admin UI to create, list, and revoke subscriptions, never let "who gets notified" live in application code.
Generate a real secret per subscription. Use a cryptographically secure random generator (e.g. 32+ bytes from your language's CSPRNG, hex or base64 encoded), not a UUID and not a password style string. Show it to the subscriber once at creation time. Store only what you need to compute the signature later, plaintext storage is normal here since you need it to sign, but treat the table like the sensitive data it is (restricted access, not exposed by any list subscriptions API).
Separate "event happened" from "event delivered." When your domain logic produces an event, write it to an events table in the same transaction as the business change that caused it (or immediately after, with a durable outbox pattern), before any HTTP call is attempted. This is the at least once guarantee's foundation: the event now survives even if your process crashes before a single delivery attempt.
Fan out to deliveries. For the new event, look up all active subscriptions whose event type list matches, and insert one deliveries row per matching subscription, each starting in a pending state. This is a pure data operation, no network calls yet, so it's cheap to make transactionally safe.
Deliver asynchronously, off a queue or poller. A worker picks up pending deliveries, builds the payload, computes an HMAC signature over the raw JSON body using that subscription's secret, and POSTs it with headers carrying the signature, a timestamp, and a unique delivery ID (not just the event ID, a delivery ID lets a subscriber distinguish this attempt from a retry of the same event, and lets you distinguish it in your own logs).
Treat only 2xx as success. Any non 2xx response, connection failure, or timeout marks the delivery failed for this attempt and hands it to the retry path (Lesson 8 covers the backoff schedule, for now, know that "failed" is not "abandoned"). Never treat a 3xx redirect as success; don't follow redirects on a webhook POST at all, since a redirect to an attacker controlled host is a classic SSRF adjacent risk.
Record every attempt, not just the outcome. Each delivery attempt (timestamp, response code, response body snippet, latency) should be logged against the delivery row or a child attempts table. This is what Lesson 9's observability and manual replay tooling reads from, if you don't capture it now, you can't build that later without a data migration.
Give subscribers a way to verify you. Publish your signing scheme (HMAC SHA256 over the raw body, with the algorithm and header names documented) the same way Stripe, GitHub, and every other credible provider does. Include a timestamp in the signed payload so subscribers can reject stale replays, you're now on the other side of Lesson 4, and a subscriber implementing it correctly will thank you for making it possible.

Produce the artifact.

Build the smallest complete slice: one event type, one subscription, one signed delivery, end to end. Language agnostic pseudocode, but concrete enough to port directly.

Two things worth pointing at explicitly in this artifact: is the delivery ID, and it changes every retry attempt of the same event only if you model retries as new delivery rows (some providers do; many instead keep one delivery row and increment attempt count, sending the same delivery ID on every retry so the subscriber's dedupe by ID from Lesson 5 actually works). Pick the second model, a stable delivery ID across retries of the same logical delivery is what makes your subscribers' idempotency possible. If you mint a new ID on every retry, you've just handed every subscriber the exact duplicate detection problem Lesson 5 solved, except now it's unsolvable on their end because the ID keeps changing for what is, semantically, one delivery.

Pitfalls.
Calling the subscriber synchronously inside the request that caused the event. If creating an order also blocks on POSTing to three webhook subscribers, one slow or dead subscriber now makes your own users wait, or your event never gets recorded at all if that synchronous call throws. Fan out must be decoupled from the triggering request (this is Lesson 6's fast ack principle, now applied to your outbound side too).
Attempt then persist instead of persist then attempt. If the event row is written only after a successful delivery, a crash between the domain action and the delivery call loses the event permanently, with no record it should have existed. Durability has to come first, delivery attempts second, always.
One secret for all subscribers. This turns a single leaked secret (subscriber side logging, a committed, a compromised support agent) into a universal forgery key for every customer on the platform. Per subscription secrets contain the blast radius to one relationship.
No distinct from the event ID. Without a delivery identifier, subscribers can't tell "this is a retry of the same delivery" from "this is a second, independent event with the same content", you've broken their idempotency before they even wrote a line of code.
Following redirects on delivery POSTs. A subscriber's URL that later 302s to an internal address (misconfiguration, or a compromised DNS) turns your delivery worker into an SSRF tool against your own infrastructure or theirs. Disable redirect following on outbound webhook calls.
Treating "2xx" loosely. A 200 with an error body, or worse, accepting any non 5xx as success, defeats the purpose of a status code contract. Require a clean 2xx and nothing else; document that requirement for subscribers so they know a 500 means "please retry me."
No cap on payload size or delivery timeout. An unbounded worker thread waiting on a subscriber that never responds will eventually starve your delivery pool. Set an aggressive timeout (single digit seconds) and a fixed payload size ceiling.
Exposing the signing secret anywhere after creation. List/show endpoints for subscriptions should return metadata, never the secret itself, past the initial creation response, the same principle as never re displaying an API key.

Terms used.
Subscription, a stored record of one subscriber's interest: target URL, event types, signing secret, active status. The unit of "who gets told what."
Event, a durable record that something happened in your system, independent of whether or how it gets delivered.
Delivery, one subscription's attempt (and retries of that attempt) to receive one event. One event can produce many deliveries; each has its own outcome and retry history.
At least once delivery, the guarantee that every event will be delivered to every active matching subscription one or more times, achieved by persisting the event before attempting delivery and retrying failures rather than discarding them.
Fan out, the step of turning one event into N delivery records, one per matching active subscription.
Delivery worker, the process (queue consumer, poller, background job) responsible for actually making the outbound HTTP call and recording its outcome, decoupled from the request that created the event.
Signing secret (per subscription), a unique, high entropy secret shared with exactly one subscriber, used to HMAC sign every delivery sent to their endpoint.
X Webhook Id (delivery ID), a stable identifier for one logical delivery, unchanged across retries of that same delivery, that lets the subscriber's own dedupe logic work.

Going deeper.
Read how an established provider documents its delivery model and signature scheme from the outside, Stripe's webhook and GitHub's webhook documentation are both public and describe exactly the header/signature contract this lesson built a minimal version of. Comparing their documented headers to the pseudocode above is a good gut check on what "production grade" looks like once you strip the marketing.
The outbox pattern (writing the event in the same transaction as the domain change, then a separate process reads the outbox and dispatches) is the standard way to guarantee "event happened" and "event recorded" never diverge, even under partial failure. Worth a dedicated look if your framework/database supports transactional outboxes or change data capture.
Lesson 8 (Retry Budgets and Backoff) picks up exactly where in this lesson's artifact is left as a stub, that's deliberate; retry policy is a big enough topic to earn its own lesson.

Check yourself.
Why does inserting the events row have to happen before any HTTP delivery attempt, rather than after a successful delivery?
Why should each subscriber get their own signing secret instead of one shared secret for the whole provider?
What's the difference between an event ID and a delivery ID, and why does a retry of the same delivery need to keep the same delivery ID rather than mint a new one?
Why must the delivery worker be decoupled from the request that triggered the event, instead of calling subscribers synchronously inline?
Why should a webhook delivery client disable HTTP redirect following?

Answers
If the event is only recorded after a successful delivery, a crash or failure between "the thing happened" and "delivery succeeded" leaves no record the event ever existed, it's lost with no trace, for every subscriber, permanently. Recording first makes the event durable regardless of what happens to any delivery attempt.
A shared secret means one leak (a logged header, a compromised subscriber system) lets an attacker forge webhook payloads to every subscriber, not just the compromised one. Per subscriber secrets contain a leak to a single relationship.
The event ID identifies the thing that happened and stays constant across every subscriber and every retry. The delivery ID identifies one subscription's attempt series for that event and must stay constant across retries of that specific delivery so the receiving subscriber can dedupe "same delivery, retried" from "different delivery." Minting a new delivery ID on each retry breaks the subscriber's ability to do that.
A synchronous call ties your own request latency and reliability to a stranger's endpoint, if their server is slow or down, your users wait or your own transaction fails, and if it fails before the event is durably recorded, you lose the event too. Decoupling means the event is safe the instant it's persisted, and delivery becomes a retryable background concern.
A redirect target is attacker influenced or can be silently reconfigured (DNS changes, misconfigured proxies) after you've already validated the original URL, and following it can turn your delivery worker into a tool for hitting internal or unintended addresses, an SSRF shaped risk you avoid entirely by refusing to follow redirects.

TL;DR.
Becoming a provider means modeling subscriptions, events, and deliveries as three distinct, durable records, not bolting an HTTP call onto your business logic.
Persist the event before attempting delivery; that ordering is what "at least once" actually means, not the retries themselves.
Fan out (event becomes one delivery row per matching active subscription) is a pure data operation; the actual HTTP call happens later, off a worker, decoupled from the request that caused the event.
Every subscription gets its own high entropy signing secret; a shared secret turns one leak into a platform wide forgery key.
Sign the raw body with HMAC using the subscription's secret; include a timestamp so subscribers can reject stale replays (mirrors Lesson 4, now from the other side).
Send a stable delivery ID that does not change across retries of the same delivery, that's what lets a subscriber's dedupe logic (Lesson 5) actually work.
Only 2xx counts as success; anything else is a failed attempt that hands off to the retry path, not a discarded event.
Never follow redirects on outbound delivery POSTs, and bound every delivery with a short timeout so one dead subscriber can't starve your worker pool.
Log every attempt (status, latency, response snippet) against the delivery, this is the data Lesson 9's dead letter and replay tooling will need.


Part 12. Retry Budgets And Backoff.

Retry Budgets and Backoff.
Failed deliveries get retried on a schedule that backs off, jitters, and eventually gives up, because a dead endpoint should cost you a queue, not a fire.

Tier: 8/10 Retry Budgets Lesson handle:

Intuition.

You called someone and they didn't pick up. What do you do? You don't redial every second for the next six hours, that's harassment, and it doesn't make them answer any faster. You also don't call once and give up forever, maybe they were in the shower. What you actually do is call again in a few minutes, then in half an hour if that fails, then tomorrow, and at some point, after enough silence, you stop calling and leave it to them to reach out.

That's the whole lesson. As a webhook provider, every delivery you send is a phone call to someone else's server. Sometimes it doesn't pick up: their box is redeploying, their database is under load, a load balancer hiccups, a network blip eats the packet. None of that is your fault, and none of it means "give up immediately." But it also doesn't mean "call forever", an endpoint that's been dead for three days doesn't deserve infinite bandwidth from your retry worker, and your queue doesn't deserve to fill up with attempts against a corpse.

Retry budgets and backoff are the discipline that turns "keep trying" from a liability into a policy: how long do you wait between attempts, how much do you randomize that wait so a thousand failed deliveries don't all retry in the same instant, and when do you stop and call it dead.

What's actually happening.

Lesson 7 made you a provider: you emit signed events to subscriber endpoints, at least once. "At least once" is doing a lot of work in that sentence, it's a promise, and this lesson is where you keep it. A promise to deliver at least once is worthless if your only mechanism is "try it one time and shrug if it 500s."

Every delivery attempt ends in one of three buckets:
Success, the subscriber returned 2xx within your timeout. Done, mark it delivered.
Retryable failure, timeout, connection refused, 5xx, or 429 (rate limited). This is the subscriber's server having a bad moment, not a rejection of the request itself. Try again later.
Non retryable failure, 4xx other than 429 (400, 401, 403, 404, 410 Gone). The subscriber's server is fine; it's telling you the request itself is wrong, bad signature, unknown event type, endpoint decommissioned. Retrying the identical request will fail the identical way, forever. Don't.

That three way split is the single most skipped piece of logic in homegrown webhook systems. It's common to see providers retry a 401 fifty times over three days because "retry on failure" got implemented as "retry on non 2xx" without reading the status code. That burns your retry budget on a request that was doomed from attempt one, and it starves the endpoints that are actually recoverable.

For the retryable bucket, the question becomes: how long do you wait before the next attempt? Three failure modes if you get this wrong:
Retry too fast, you hammer a server that's already struggling, making the outage worse (this is the mechanism behind cascading failures and "retry storms").
Retry too slow, a blip that resolved in ten seconds doesn't get redelivered for an hour, and the subscriber's data is stale the whole time.
Retry in lockstep, if every failed delivery across every subscriber retries at exactly 1s, 2s, 4s, 8s from the moment it failed, and you had a five minute outage that failed 10,000 deliveries simultaneously, all 10,000 retries land on the subscriber's server in the same instant, every time. You've built a self inflicted DDoS with a schedule.

Exponential backoff solves the first two: each retry waits longer than the last (1s, 2s, 4s, 8s, 16s.), so early retries catch quick blips and later retries stop hammering a server that's genuinely down. Jitter, adding randomness to each wait, solves the third: instead of every delivery waiting exactly 8s, each one waits somewhere in a randomized range around 8s, so retries spread out instead of arriving in a synchronized wave.

And a retry budget bounds all of it: a maximum number of attempts, or a maximum elapsed time, or both, after which you stop and route the delivery somewhere else (the dead letter queue, that's next lesson) rather than retrying forever. Without a budget, a subscriber that's been offline for two weeks still has your workers dutifully retrying every few hours, forever, for an event nobody will ever read.

There's a second, related decision baked into all of this: what do you do about the endpoint, not just the delivery? If a single subscriber has failed twenty consecutive deliveries, retrying delivery number 21 immediately is optimistic to the point of wasteful, you already know, with high confidence, that it's going to fail too. Providers that mature track endpoint health and can pause or disable delivery to a chronically failing endpoint, notifying the subscriber (email, dashboard banner) rather than quietly burning cycles against a server that's been down since last Tuesday.

A delivery has its own lifecycle independent of the event, retryable failures loop through backoff until the budget runs out, non retryable failures skip straight to dead lettered.
Common misconception: "Retry on any failure" and "retry on any non 2xx" are treated as the same thing. They're not. A 404 from a subscriber that deleted their endpoint, or a 401 from a rotated secret, will never succeed no matter how many times you resend it. Retrying those isn't resilience, it's a wasted budget slot that could've gone to a delivery that actually had a chance.

The workflow (copy this).

This is the retry logic a provider runs for every failed delivery attempt, from the moment of failure through either eventual success or exhaustion.
Classify the failure the instant the attempt fails.
Look at what actually happened, not just "it wasn't 2xx":
No response / connection refused / timeout becomes retryable.
5xx becomes retryable (the server is having problems).
429 becomes retryable, and if the response carries a header, respect it as a floor for the next attempt instead of your own backoff curve.
4xx other than 429 becomes non retryable. Mark the delivery failed and stop. Don't schedule another attempt.
For retryable failures, compute the next attempt time with exponential backoff plus jitter.
The standard shape is "full jitter": pick a base delay that doubles each attempt, cap it at a maximum, then choose the actual wait as a random value between zero and that capped delay.

Attempt 1 might wait anywhere from 0 2s, attempt 2 from 0 4s, attempt 3 from 0 8s, and so on up to the 1 hour cap. The randomization is what keeps retries from an outage all resolving in lockstep.
Check the retry budget before scheduling another attempt.
Two independent limits, and you stop when either is hit:
Attempt count, e.g., no more than 15 attempts total.
Elapsed time since first attempt, e.g., stop retrying an event after 24 72 hours regardless of attempt count, because a three day stale event is often no longer useful to the subscriber even if delivered.

If either limit is reached, stop retrying this delivery. Route it to the dead letter store (next lesson covers what happens there) instead of scheduling attempt number 16.
Persist delivery state after every attempt, not just at the end.
Each attempt, timestamp, status code or error, next scheduled retry time, gets written to a delivery attempts record tied to the delivery. This is what your future observability tooling (lesson 9) reads to answer "why hasn't this subscriber gotten their events." If you only keep the latest status, you lose the story of how it failed, which is exactly what a subscriber's support ticket is going to ask about.
Track endpoint health across deliveries, separate from any single delivery's retry state.
Maintain a rolling count (or a "consecutive failures" counter) per subscriber endpoint. When it crosses a threshold, say, 100 consecutive failed deliveries, or every delivery failing for the past 24 hours, flip the endpoint to unhealthy or paused.
When an endpoint is paused, stop attempting new deliveries to it, don't queue and fail them.
A paused endpoint should short circuit: incoming events for that subscriber go straight to a held/paused state without ever making an HTTP call, until either the subscriber re verifies their endpoint or a human/automated health check un pauses it. This is the difference between a retry budget (per delivery) and a circuit breaker (per endpoint), you need both, because without the circuit breaker, every new event to a dead endpoint independently spends its own full retry budget hammering a server you already know is gone.
Notify on state transitions, not on every failure.
Don't email the subscriber on attempt number 1's 500, that's noise and it will train them to ignore your emails. Do notify when an endpoint transitions to unhealthy/paused, and again if it stays that way long enough that events are accumulating unprocessed. That transition is the signal a human on their end actually needs to act on.

Two separate gates run on every failure: is this individual delivery still inside its retry budget, and is the endpoint itself still healthy enough to keep sending to.

Produce the artifact.

Write the backoff calculator and the endpoint circuit breaker as code you could actually drop into a retry worker. Keep it framework agnostic pseudocode in a real language, the shape matters more than the runtime.

The two structures are deliberately decoupled: should retry/schedule next attempt operate on a single delivery's own attempt count and elapsed time, while EndpointHealth operates on the endpoint across all deliveries. A delivery can still be inside its own budget while the endpoint it's aimed at has already been paused, in that case, the endpoint check wins and the delivery goes straight to the dead letter path without spending its remaining attempts.

Pitfalls.
Retrying non retryable failures. The single most common bug: treating every non 2xx the same and retrying a 401 or 404 exactly as hard as a 503. Read the status code before deciding to retry.
No jitter, or jitter that's too narrow. Pure exponential backoff with no randomization means every delivery that failed at the same moment (a real outage will fail thousands simultaneously) retries in lockstep forever, hitting the recovering server in synchronized waves that can re trigger the outage. Full jitter, randomizing between 0 and the capped delay, not just adding a small random offset to a fixed delay, spreads that load properly.
No cap on the backoff delay. Naive exponential backoff  grows unbounded, by attempt 20 you're waiting years. Always cap the per attempt delay at something sane (an hour, a few hours) even if the retry window extends longer.
No retry budget at all. "Keep retrying until it works" against a subscriber that shut down their service six months ago means your queue holds that zombie delivery forever, consuming worker cycles and DB rows for nothing anyone will ever see. Bound it by both attempt count and elapsed time.
Per delivery retries but no per endpoint circuit breaker. Without endpoint level health tracking, a dead subscriber doesn't just cost you one delivery's retry budget, it costs you every subsequent event's full retry budget, independently, because each new delivery has no memory of the last one's failures. At scale this is the difference between a graceful pause and a self inflicted retry storm against your own outbound bandwidth.
Ignoring. A 429 with a header is the subscriber explicitly telling you their rate limit window, retrying sooner than that isn't resilience, it's ignoring an instruction and guaranteeing another 429.
Notifying on every single failed attempt. Emailing a subscriber "delivery failed" on attempt number 1 out of 15 trains them to ignore your alerts by the time the endpoint is genuinely dead. Notify on state transitions (endpoint paused), not individual attempts.
Confusing "retry budget exhausted" with "delete the event." Exhausting retries doesn't mean the event is gone, it means it needs a different home. That's the dead letter queue, which is the next lesson; don't drop the delivery record just because the automated retries stopped.
Retrying with a fresh timestamp/signature per attempt when the subscriber expects the original. If your signing includes a timestamp (lesson 3/4 territory, mirrored on the provider side), make sure retries resend the original event payload and signature rather than re signing with "now", the subscriber's own replay protection window could reject a retry that looks like a suspiciously late arriving fresh request if you get this wrong, though most designs sign at emission time once and never re sign per attempt for exactly this reason.

Terms used.
Exponential backoff, increasing the wait time between retry attempts geometrically (e.g., doubling), so early retries are fast and later ones space out.
Jitter (full jitter), randomizing the actual wait time within a range (0 to the computed backoff delay) rather than using a fixed value, so many simultaneously failed retries don't all fire again at the same instant.
Retry budget, a bounded limit (max attempts, max elapsed time, or both) on how long/how many times a single delivery will be retried before it's given up on.
Retryable vs. non retryable failure, a retryable failure (timeout, 5xx, 429) suggests a transient server problem worth retrying; a non retryable failure (4xx other than 429) suggests the request itself is invalid and retrying identically will fail identically.
header, an HTTP response header (used with 429 and some 503s) telling the caller the minimum time to wait before retrying; should be treated as a floor on your own backoff calculation.
Circuit breaker, a pattern that stops sending requests to a target once it's shown a pattern of consistent failure, rather than retrying each one individually, until the target shows signs of recovery.
Endpoint health / consecutive failures, a running count, tracked per subscriber endpoint (not per delivery), used to decide when to trip the circuit breaker and pause deliveries to that endpoint.
Dead letter (preview), where a delivery goes once its retry budget is exhausted; the storage and manual replay tooling around it is the subject of the next lesson.

Going deeper.
Look up "AWS Architecture Blog: Exponential Backoff and Jitter" (Marc Brooker), the canonical writeup that popularized "full jitter" as the preferred strategy over naive exponential backoff or "equal jitter," with the reasoning for why full jitter minimizes total work done against a recovering system.
Look at how Stripe's and GitHub's public webhook documentation describe their own retry schedules and endpoint disable behavior, providers with large public subscriber bases have published their real backoff curves and disable thresholds, which are a useful sanity check against whatever numbers you pick.
Read up on the "thundering herd" problem in distributed systems generally (not webhook specific), it's the same shape of problem as unjittered retries, and shows up in cache stampedes, connection pool reconnects, and cron triggered batch jobs too.

Check yourself.
A subscriber's endpoint returns on delivery attempt number 1. What should happen on attempt number 2, and why?
Why is jitter necessary in addition to exponential backoff, what specific failure mode does backoff alone not solve?
What's the difference between a delivery's retry budget and an endpoint's circuit breaker, and why do you need both instead of just one?
A 429 response includes. Your computed backoff delay for that attempt number is 45 seconds. What delay do you actually use, and why?
An endpoint has been paused by the circuit breaker after 100 consecutive failures. A new event is emitted for that subscriber five minutes later. What should happen to it?

Answers
There should be no attempt number 2, a 401 is a non retryable failure (client error class, not 429). It signals something is wrong with the request itself (bad signature, revoked secret), and retrying the identical request will produce the identical 401 forever. Mark the delivery failed and route it toward the dead letter path instead of scheduling a retry.
Backoff alone controls how long any single delivery waits between its own attempts, but it doesn't prevent many different deliveries that failed at the same moment (a real outage) from retrying in perfect lockstep, attempt 2 for all of them lands at the same computed delay, hitting the recovering server in synchronized waves. Jitter randomizes each delivery's actual wait within the backoff computed range so retries spread out over time instead of arriving as a wave.
A retry budget bounds a single delivery's attempts (count and/or elapsed time) before it's given up on. A circuit breaker tracks the endpoint's health across all deliveries and stops sending new attempts to it once it's shown a sustained failure pattern. Without the circuit breaker, every new event to a dead endpoint independently burns its own full retry budget against a target you already know is down; without the per delivery budget, a single event could theoretically retry forever even if the endpoint is otherwise healthy.
Use 300 seconds (the value), not the computed 45. is the subscriber explicitly stating their required wait (often a rate limit window); it should be treated as a floor on the backoff calculation, overriding a shorter computed delay.
It should not trigger an HTTP delivery attempt at all, the endpoint being paused means the circuit breaker short circuits new deliveries before they hit the network. The event should be held/queued in a paused state until the endpoint is re verified or un paused, rather than spending a retry attempt (and a network call) against a target already known to be failing.

TL;DR.
Classify every failed delivery before deciding to retry: retryable (timeout, 5xx, 429) vs. non retryable (4xx other than 429), never retry the non retryable bucket.
Use exponential backoff (delay doubles each attempt, capped at a max) plus full jitter (randomize the actual wait within that range) so retries spread out instead of arriving in synchronized waves.
Respect as a floor on your computed delay when a subscriber sends it.
Bound every delivery with a retry budget, both max attempt count and max elapsed time, and stop when either is hit.
Exhausting a budget doesn't delete the event; it routes the delivery to a dead letter store (next lesson).
Track endpoint health separately from per delivery retries: a circuit breaker pauses deliveries to a chronically failing endpoint so new events don't each independently burn a full retry budget against a target you already know is dead.
Notify subscribers on endpoint state transitions (paused/resumed), not on every individual failed attempt.
Persist every attempt's outcome, not just the latest, that history is what delivery observability (lesson 9) is built on.


Part 13. Dead Letter And Replay.

Dead Letter and Manual Replay.
When retries run out, the delivery doesn't get to just vanish, it goes somewhere you can see, inspect, and fire again.

Tier: 9/10 Dead Letter & Replay Lesson handle:

Intuition.

You've built retry budgets and backoff (Lesson 8). Eventually, for some subscriber endpoints, the budget runs out anyway. Maybe their server was down for three days. Maybe they shipped a bug that 500s on your payload shape. Maybe their SSL cert expired over a long weekend. Whatever the cause, you now have deliveries that exhausted every retry attempt and will never succeed on their own.

The naive systems do one of two things, both bad. Either they retry forever, burning queue capacity and creating unbounded backlogs that starve healthy subscribers, or they silently drop the delivery and move on. Silent dropping is the worse sin, from the subscriber's point of view, an event just never happened. Their downstream state quietly diverges from yours, and nobody notices until a customer complains that an order never triggered a fulfillment, weeks later, and now you're doing forensic archaeology in application logs trying to reconstruct what happened.

The fix is a third path: a dead letter store. When a delivery exhausts its retry budget, you don't retry it and you don't discard it, you park it. Parked deliveries are visible, queryable, and replayable. A human (or an automated remediation) can look at what failed, understand why, fix the root cause, and manually fire the delivery again. This is the same pattern used in message queuing generally (dead letter queues in SQS, RabbitMQ, Kafka) applied to the specific shape of outbound webhook delivery.

The second half of this lesson is what makes the dead letter store actually useful: observability. A dead letter store nobody looks at is just a slower way of dropping events. You need per delivery visibility, status, attempt history, response bodies, timing, surfaced somewhere a human can act on it quickly, plus a replay mechanism that's safe to use under pressure.

What's actually happening.

Walk through the lifecycle of one delivery from the provider's side. You emit an event. You attempt delivery. It fails, connection refused, timeout, or a non 2xx status. Per Lesson 8's budget, you schedule a retry with exponential backoff and jitter. It fails again. And again. Eventually you hit the budget ceiling: max attempts reached, or max elapsed time reached, whichever your policy defines.

At that moment, the delivery transitions out of the retry queue and into a terminal but recoverable state. This is the dead letter store. It is not the same as "succeeded" (2xx received) and it is not the same as "abandoned forever", it's a holding state that says: this needs a human, or needs the subscriber to fix something on their end, or needs a manual retry once the subscriber's outage clears.

What goes into a dead letter record matters. At minimum you need enough to answer "why did this fail" without re deriving it from scratch:
The event: ID, type, payload (or a pointer to it), created at timestamp.
The target: which subscriber, which endpoint URL, which subscription.
The attempt history: how many tries, timestamps of each, response status code and (truncated) response body for each, and the specific error for network level failures (DNS failure, connection refused, TLS handshake failure, timeout).
The final disposition: why retries stopped, budget exhausted vs. endpoint disabled vs. some other terminal signal.

That attempt history is the part teams skip and then regret. When a subscriber emails asking "why didn't we get event X," the difference between "here are the five 503s your server returned between 2:14 and 2:47am with these response bodies" and "we don't know, it's in dead letter" is the difference between a five minute support interaction and an escalation.

Manual replay is the second piece. A replay tool needs to do more than "hit the URL again." It needs to:
Let you select deliveries by filter, by subscriber, by event type, by time range, by failure reason, because when an endpoint is down for three hours, you might have hundreds of dead lettered deliveries and want to replay them as a batch once the endpoint recovers.
Re run delivery exactly as it would have happened live: same signing process, same headers, a fresh timestamp (or the original, depending on your replay protection design, more below), same idempotency relevant event ID.
Record the replay attempt as its own attempt in the history, so the audit trail shows "originally failed 5 times, manually replayed on 2026 07 14, succeeded."
Not silently duplicate fire something that actually succeeded after the dead letter record was created but before someone clicked replay (a race you should either lock against or make safely idempotent on the subscriber's side, which is why Lesson 5's idempotency guidance matters just as much to a provider as to a consumer).

Notice the replay protection interaction. If you taught your subscribers (Lesson 4) to reject events with old timestamps, a naive replay that resends the original payload with its original timestamp will get bounced by every well behaved subscriber. Your replay tool has to either re sign with a current timestamp (treating it as a fresh delivery attempt of the same logical event) or your signature scheme has to accommodate a legitimate provider initiated replay. Most providers solve this by re signing at replay time, the event ID and payload stay identical (so the subscriber's dedupe logic in Lesson 5 correctly treats it as the same logical event), but the signature and timestamp are regenerated for the new delivery attempt. This is worth calling out explicitly in your subscriber facing docs: "a replayed delivery has a new signature and timestamp but the same event ID."

Observability is what turns a dead letter store from a compliance checkbox into an operational tool. At minimum, expose:
A per subscriber delivery success rate, so you can proactively flag endpoints trending toward disablement before they get there.
A per delivery detail view: full attempt history, response codes/bodies, replay button.
Alerting when dead letter volume spikes for a given subscriber, that's your signal something changed on their end (or yours).
A distinction between "endpoint is currently failing but under budget" (still retrying) and "endpoint exhausted budget and is dead lettered" (needs attention) and "endpoint auto disabled" (from Lesson 8), these are three different severities and your dashboard should not blur them together.
Common misconception: "Dead letter" means "we gave up and it's gone." It actually means the opposite, it's the one guaranteed durable place the event lives specifically so it is not gone. The failure mode teams fall into isn't building the dead letter store; it's building it and then never wiring up alerting or a replay UI, so it quietly fills up and nobody looks at it until an angry customer forces a manual database query.

Here's the delivery lifecycle end to end, including where dead letter and replay sit:

Delivered and dead lettered are not the only two outcomes, dead lettered is a recoverable state that manual replay can route back into the live attempt path.

And here's the sequence when an operator investigates and replays a stuck delivery:

Replay isn't "resend the old request", it's a new signed delivery attempt that reuses the same event ID so the subscriber's dedupe logic recognizes it as the same logical event.

The workflow (copy this).
Define your dead letter trigger. Exactly when does a delivery move from "retrying" to "dead lettered"? Tie it to the retry budget from Lesson 8, max attempts exceeded, or max elapsed time exceeded, whichever fires first. Write this down as an explicit rule, not an implicit side effect of your retry loop terminating.
Design the dead letter record schema. Event ID, event type, payload reference, subscriber/endpoint ID, full attempt history (timestamp, status code, truncated response body, error class per attempt), final disposition reason, created at, and a mutable status field (dead lettered / replayed pending / resolved).
Persist on exhaustion, don't just log it. When the retry loop gives up, write the dead letter record to durable storage in the same transaction (or same logical operation) that marks the delivery as no longer retrying. A gap here is where events silently vanish, the retry loop stops but nothing captures the record.
Build the query/list view first. Before the replay button, build the ability to filter dead lettered deliveries by subscriber, event type, and time range, and to see the attempt history for any one of them. This is the debugging tool your own team uses constantly; get it right.
Build replay as its own signed delivery attempt. Don't literally resend cached HTTP bytes. Re run the signing step with a current timestamp, keep the event ID and payload identical, and issue it through the same code path a live delivery would use so it gets the same retry/backoff protections if it fails again.
Record every replay as an attempt in the same history. A replayed delivery isn't a new object, it's a continuation of the original delivery's story. Your dashboard should show "8 attempts total (5 automatic, 3 manual replays), succeeded on replay number 2."
Support batch replay by filter. When an endpoint recovers after an outage, an operator should be able to replay "everything dead lettered for subscriber X in the last 6 hours" in one action, not click through records one at a time.
Wire up alerting on dead letter volume, not just individual failures. A single dead lettered delivery might be a fluke. A subscriber accumulating 50 dead lettered deliveries in an hour is an incident, alert on the rate, per subscriber.
Set a retention/archival policy. Dead lettered records shouldn't live forever unactioned. Decide how long they stay actively replayable before they're archived (moved to cold storage, summarized, or, after a defined window and explicit sign off, discarded), and make sure "archived" is distinguishable from "silently deleted."

Produce the artifact.

Design the dead letter record schema and the replay flow for a webhook provider. Concretely, produce:
A dead letter record schema (as a table or struct definition) covering: event id, event type, subscriber id, endpoint url, payload ref, attempts (array of timestamp, status code, response body excerpt, error class ), disposition reason, status, created at, last attempt at.
A one paragraph replay algorithm describing exactly what happens when an operator clicks "Replay" on one record, what gets re signed, what stays identical, how the attempt history gets updated, and how a concurrent "it actually succeeded already" race is handled.
Three alert rules you'd wire to this system, each with a trigger condition and who/what it notifies (e.g., "dead letter rate for a single subscriber exceeds N per hour in a rolling window page on call / notify subscriber's account owner").

Sketch this as a short design note; no code framework required, but be concrete about field names and the exact sequence of the replay algorithm, vague answers here are the ones that fall apart in a real incident.

Pitfalls.
Dead lettering without an alert. A dead letter store that nobody is notified about is a silent drop system with extra steps. Wire the alert before you ship the feature, not after the first incident.
Replaying the raw original request bytes. If your subscribers enforce replay protection (Lesson 4) with a timestamp freshness check, resending the original signed request will get rejected by every endpoint that's actually secure. Re sign at replay time.
Losing the response body on failed attempts. A dead letter record that only says "failed, status 500" gives you nothing to debug with. Store a truncated response body (cap it, don't store arbitrary subscriber controlled megabytes) alongside every attempt.
Treating dead letter as a queue instead of a store. A queue implies FIFO processing and eventual drain. A dead letter store should be queryable and filterable, operators need to jump straight to "subscriber X's failures," not page through everything chronologically.
No batch replay. If your only replay affordance is one record at a time, a three hour outage at a busy subscriber turns into an hour of an operator clicking the same button hundreds of times. Build filter then replay all from day one.
Unbounded dead letter growth with no retention policy. Storage that grows forever with no archival plan becomes its own operational problem, and eventually someone deletes records in a panic without a policy behind it, destroying an audit trail you needed.
Replay racing with a late arriving success. If attempt 5 succeeds right as an operator clicks replay on the same dead lettered record, you can double deliver. Either lock the record during replay or lean on your idempotency guidance (Lesson 5) and make sure the subscriber side would safely absorb the duplicate.
Conflating "dead lettered" with "endpoint disabled." These are different signals from Lesson 8's world (a chronically dead endpoint gets disabled) and this lesson's world (an individual delivery exhausted its budget). A healthy, active endpoint can still have individual dead lettered deliveries from a transient blip; don't let your dashboard imply the endpoint itself is broken when only one delivery failed.

Terms used.
Dead letter store, durable storage for deliveries that exhausted their retry budget without succeeding; distinct from a delivery queue.
Retry budget, the bounded number of attempts or elapsed time a delivery gets before it's considered exhausted (Lesson 8).
Manual replay, an operator or automation triggered re delivery of a dead lettered event, re signed as a fresh attempt.
Attempt history, the per delivery log of every try: timestamp, outcome, response detail, used for debugging and audit.
Disposition reason, the recorded explanation for why a delivery stopped retrying (budget exhausted, endpoint disabled, manually cancelled).
Batch replay, replaying a filtered set of dead lettered deliveries in one operation, typically after a subscriber's outage clears.
Delivery observability, the aggregate visibility layer (dashboards, per subscriber success rates, alerting) built on top of individual delivery and dead letter records.
Idempotency key / event ID, the stable identifier that stays constant across original and replayed delivery attempts, letting the subscriber's dedupe logic recognize them as the same logical event (Lesson 5).

Going deeper.
Compare this pattern to dead letter queues in general message queuing systems (SQS DLQs, RabbitMQ dead letter exchanges, Kafka's error topic pattern). The concept predates webhooks specifically; webhooks just apply it at the HTTP delivery layer with the added wrinkle of needing to re sign on replay.
Look at how a couple of real webhook providers expose this to their own customers, many platforms that emit webhooks (payment processors, communication platforms) give subscribers a dashboard of their own recent deliveries, including failed ones, with a subscriber triggerable replay button. That's the same pattern, exposed one layer further out, letting subscribers self serve instead of filing a support ticket.
Think about the archival tier: once a dead lettered delivery is truly done (replayed successfully, or explicitly abandoned after review), where does the record go? Some teams keep a permanent low cost audit trail (event happened, all attempts, final outcome) separate from the "actionable" dead letter store, so compliance/audit needs don't bloat the operational table you query during incidents.
Consider how disposition reasons feed back into Lesson 8's endpoint health tracking, a spike in dead lettered deliveries for one subscriber is exactly the signal that should accelerate (or explain) that endpoint's path toward auto disablement.

Check yourself.
Why is "dead lettered" not the same thing as "failed forever" or "dropped"?
Why can't a replay tool simply resend the exact original signed HTTP request?
What's the difference between a dead lettered delivery and a disabled endpoint, and why does conflating them on a dashboard cause confusion?
Name two fields that belong in every attempt record, and explain what each lets you debug that a bare status code alone wouldn't.
Why does batch replay matter more than single record replay for operational usability?

Answers
Dead lettered means retries are exhausted but the event is durably stored and recoverable via manual replay, it's a terminal but recoverable state, not a discard. "Dropped" implies the event is gone with no path back; "failed forever" implies no recovery is possible, when in fact replay is the whole point of the store.
If subscribers enforce timestamp based replay protection (Lesson 4), a stale timestamp on a resent original request gets rejected as a possible replay attack. The replay tool has to re sign with a current timestamp while keeping the event ID and payload identical, so it looks like a fresh legitimate delivery attempt of the same logical event.
A dead lettered delivery is one specific event that exhausted its budget, the endpoint itself may otherwise be healthy. A disabled endpoint (Lesson 8) is a broader judgment that the endpoint is chronically failing and shouldn't keep receiving live traffic. Blurring them on a dashboard makes an isolated blip look like a systemic outage, or hides a genuinely broken endpoint behind a list of "just a few failed deliveries."
Response status code plus a truncated response body (or error class for network failures), the status alone tells you it failed, but the body/error class tells you why (validation error, server error, timeout, DNS failure), which is what you actually need to diagnose without asking the subscriber.
Because failures cluster, one subscriber outage typically produces many dead lettered deliveries at once. One at a time replay turns a single root cause fix (subscriber's server came back up) into dozens or hundreds of manual clicks; filter and replay all turns it into one action.

TL;DR.
When a delivery exhausts its retry budget, route it to a durable dead letter store, never silently drop it, never retry forever.
Store the full attempt history per delivery: timestamp, status code, truncated response body, error class, plus a disposition reason.
Manual replay is a new signed delivery attempt with a current timestamp, not a resend of old bytes, but it reuses the same event ID so subscriber dedupe (Lesson 5) treats it as the same logical event.
Support batch replay by filter (subscriber, event type, time range), real incidents produce clusters of dead lettered deliveries, not one at a time.
Guard against double delivery races between a late automatic success and a manual replay.
Build the query/filter view before the replay button, it's the tool your team debugs with daily.
Alert on dead letter volume per subscriber, not just individual failures, a spike is the real incident signal.
Distinguish "dead lettered delivery" (one event, budget exhausted) from "disabled endpoint" (Lesson 8's broader health judgment) on your dashboards.
Set a retention/archival policy so the store doesn't grow unbounded and unactioned records don't vanish without a trace.
A dead letter store nobody is alerted about is functionally the same as silently dropping events, visibility is the feature, not a nice to have.


Part 14. Versioning And Delivery Contracts.

Versioning and Delivery Contracts.
A webhook payload is an API you shipped without a version number in the URL, treat it like one anyway.

Tier: 10/10 Delivery Contracts Lesson handle:

Intuition.

You've spent nine lessons treating webhooks as a delivery problem: get the bytes from A to B, safely, exactly once in effect, even when the network misbehaves. This lesson is about a different problem, one that doesn't show up until months after launch, when it's expensive to fix.

The delivery problem is "did the message arrive." The contract problem is "what does the message mean, and can I ever change that without breaking someone." Every webhook payload is a promise: subscribers write code against the shape of your JSON, and that code runs unattended, in production, on systems you don't control and often can't even see. The moment you ship your first payload, you've published an API, you just didn't call it one, so you didn't design it like one. No in the URL, no changelog, no deprecation policy. Just a shape that a hundred integrations quietly came to depend on.

Think about what happens to a normal REST API when you need to add a field. Nothing, additive changes are safe, clients ignore fields they don't recognize. Now think about what happens when you rename a field, change a type, or restructure nesting. You'd call that a breaking change and gate it behind a new API version, announce it, give people time to migrate. Webhook payloads are exactly as breakable as request/response APIs, but because there's no browser tab open, no immediate error message to the person who broke it, breaking changes slip out far more easily, and they break silently, at 3am, in someone else's on call rotation.

This lesson is about closing that gap: giving your payload the same discipline you'd give an API, versioning, explicit content contracts, and a deliberate choice about how much data you put in the envelope in the first place.

What's actually happening.

There are three separate decisions bundled under "versioning and delivery contracts," and conflating them is the single biggest source of confusion:

1. What shape is the payload, thin or fat?

A thin payload tells the subscriber that something happened and gives them just enough to go look it up. The subscriber calls your REST API with that ID to fetch the current state.

A fat payload embeds the full resource at the time of the event. The subscriber never has to call back.

This is a real architectural fork, not a style preference, and it has consequences for versioning: a fat payload duplicates your entire resource schema into your event schema, which means every field you add to the resource is a field you need to think about in every event that carries it. A thin payload keeps the event schema small and pushes the versioning burden onto your regular API, which you were already maintaining anyway.

2. How do you let the payload shape change over time without breaking existing subscribers?

This is versioning proper. The core techniques, roughly in order of how much they cost you:
Additive only evolution: new fields are always optional, existing fields never change type or meaning, fields are never removed. Subscribers write parsers that ignore unknown keys. This gets you a surprisingly long way and requires no version negotiation at all, it's the HTTP/JSON equivalent of "be liberal in what you accept."
Explicit payload versioning: each event carries a version identifier ( or ), and subscribers pin the version they were built against. You keep old version renderers alive alongside new ones.
Per endpoint version pinning: the subscriber declares, at subscription time, which version they want delivered, similar to how Stripe lets an account "pin" an API version. You transform the current internal event into that version's shape at send time.

3. How do you keep the transport format (envelope) stable even while the business content evolves?

The envelope, event ID, event type, timestamp, delivery ID, signature, is a different contract than the business payload nested inside it. Envelope stability matters more than payload stability, because envelope fields are what your signature verification, idempotency, and replay protection code (lessons 3 5) depend on. If you rev the envelope, every subscriber's plumbing breaks, not just their business logic. Version the envelope far more conservatively than the payload, ideally never after your first real subscriber exists.

The thing that trips people up is thinking "versioning" solves problem 1 (thin vs fat) or problem 3 (envelope stability). It doesn't, it's purely about problem 2, letting the content evolve without a flag day.
Common misconception: "We'll just add a version field and bump it whenever we change something, and subscribers will handle it." A version field with no policy behind it is decoration. Versioning only works if you commit to (a) never mutating the meaning of an existing version once shipped, (b) running old and new renderers side by side for some real overlap window, and (c) telling subscribers when old versions retire. Without that policy, "versioned" payloads break exactly as often as unversioned ones, you've just added a field nobody reads.

Thin vs fat, worked through.

Picture an e commerce platform emitting order.updated. Thin:

Fat:

The fat payload feels friendlier, the subscriber gets everything in one shot, no callback, lower latency to react. But walk through what happens six months later when you add gift wrapping. With fat payloads, every subscriber who deserializes order into a typed struct now has an unrecognized field arriving (fine if additive only and they're lenient) or, worse, you decide should become (a money object with currency) because you're expanding to multi currency, now you've broken every subscriber's parser simultaneously, on every event, forever, with no way to opt out except full schema versioning.

With thin payloads, that same multi currency change happens entirely inside your regular REST API's own versioning scheme (which you already have a Accept header or URL based story for), and the webhook payload doesn't need to change at all, it was never carrying money fields.

The tradeoff table below is honest about what fat buys you, because it isn't nothing:

Most mature providers land on thin with a summary as a middle path: include the ID plus a handful of fields that are extremely unlikely to ever need restructuring (status, a couple of denormalized display fields) but leave anything complex, nested objects, money, arrays, out, forcing a callback. That gets you low latency reaction for the common case while keeping the versioning surface small.

Choosing a version scheme.

Three schemes cover almost every real system:
Date based: human readable, communicates recency, easy to reason about "did you migrate past March." This is what you reach for if you expect infrequent, well communicated breaking changes.
Integer: simplest to compare and store, but conveys nothing about when, subscribers can't tell if v3 is a year old or a week old without a changelog.
Semver like: overkill for most webhook systems, semver's minor/patch distinction assumes automated tooling reasons about compatibility, but webhook subscribers are humans reading a changelog, not package managers doing dependency resolution. Reach for this only if you're already semver ing your whole public API and want consistency.

Whichever scheme, the mechanism is the same: store events internally in one canonical, current shape; render each subscriber's delivery through a per version transform function at send time. The transform function is the only place old version compatibility logic lives, it should not leak into your core event generation code.

One canonical event, many rendered shapes, compatibility logic lives only in the transform step, never in event generation.

The workflow (copy this).
Decide thin vs fat deliberately, per event type, not globally. High churn resources (orders, tickets, messages) lean thin; small, stable resources (a boolean status change) can be fat. Write this decision down; it's easy to drift into "fat because it was convenient that day."
Freeze the envelope early. Before your first external subscriber, lock: event id, event type, occurred at, api version (or schema version), and the signature/timestamp fields from lesson 3. These almost never change again.
Pick one version scheme (date based is the safest default) and put the version identifier in the envelope, not buried in the payload body.
Enforce additive only evolution on the current version as your default operating mode. Only mint a new version number for changes that are actually breaking: field removal, type change, meaning change, restructuring.
Build the transform layer, a pure function per historical version that takes the canonical internal event and produces that version's wire shape. Keep transforms colocated and tested; they're your compatibility promise made executable.
Let subscribers pin a version at subscription time, default new subscriptions to the current version, and make the pin visible in your dashboard/API so both you and they know what's live.
Publish a deprecation policy and a changelog, a fixed minimum support window (e.g., "we support the last N versions" or "we support a version for at least X months after superseding it") stated somewhere subscribers can find it before you need it.
When you do ship a breaking version, dual run: keep delivering the old version to pinned subscribers while the new version is live for new ones, for the full deprecation window, before ever removing the old transform.
Log which version each delivery used in your delivery observability (lesson 9), when a subscriber complains about "wrong shape," version per delivery is the first thing you'll want to check.

The subscriber never sees your canonical schema, only the version they pinned, rendered fresh on every delivery.

Produce the artifact.

Design a versioned delivery contract for one event type from a system you know (or invent one, "task.completed" for a project management tool works well). Produce:
The envelope schema, the fields that never change across versions, with the version identifier field named and typed.
Two versions of the payload body for your chosen event, an original version, and a second version reflecting one deliberate breaking change (e.g., splitting a combined name field into first name/last name, or turning a flat amount into a object). Write both as JSON.
The transform function signature (pseudocode is fine) that would render the canonical internal event into each of those two versions.
A one paragraph thin vs fat justification for your event type, referencing the tradeoff table above.
A deprecation policy sentence, how long you'll keep rendering the old version after the new one ships.

This is the artifact a real provider team would review before shipping v1 of a webhooks product, if you can produce all five pieces, you understand the difference between "we added a version field" and "we have a delivery contract."

Pitfalls.
Treating the payload as internal data that leaked out, rather than a public contract. The instant one external subscriber depends on a field, that field is load bearing forever, whether or not you designed it to be.
Silent breaking changes disguised as bug fixes. "We fixed the typo in the field name usre id becomes user id" is a breaking change wearing a bug fix costume. Ship it as a new version, not a patch.
Fat payloads that grow unbounded. A resource that starts small (a user object) accretes fields for years; a fat payload that embeds it becomes a multi kilobyte blob shipped on every event, most of which the subscriber never reads. Revisit thin/fat choices periodically, not just at launch.
No transform layer, so compatibility logic rots into the main event path. If "if version == old, do this weird thing" scatters through your core event generation code instead of living in one isolated render step, every future change risks breaking old versions by accident.
Versioning the envelope as casually as the payload. Envelope changes break signature verification and dedup logic for everyone simultaneously, treat them as almost never touch, unlike payload versions which can and should evolve.
No deprecation window, or an unenforced one. Announcing "v1 is deprecated" with no committed sunset date means it never actually sunsets, and you end up maintaining every version forever, or breaking someone without warning when you finally do remove it.
Assuming subscribers read your changelog. They won't, reliably. Pair any deprecation with active signals, response inspection, an email to registered endpoint owners, a warning header on deliveries still using an old version, not just docs.
Version pinning that isn't actually enforced at send time. If the dashboard lets a subscriber "pick" a version but your delivery code always renders current, you've built a UI lie. Test that the pin actually changes the wire bytes.

Terms used.
Envelope, the outer, stable fields of a webhook delivery (event ID, type, timestamp, version, signature) that wrap the business payload and rarely change.
Thin payload, a webhook body carrying only an event reference (IDs, minimal metadata), requiring the subscriber to call back for full state.
Fat payload, a webhook body embedding the full resource snapshot at event time, requiring no callback.
Breaking change, any change to a shipped shape that could cause an existing, correctly written consumer to misbehave: field removal, type change, meaning change, restructuring.
Additive only evolution, a discipline where new fields are always optional and existing fields are never altered or removed, avoiding the need for a new version.
Transform layer, the code path that renders a canonical internal event into a specific historical wire version, isolating compatibility logic from event generation.
Version pinning, a subscriber declaring, at subscription time, which payload version they want delivered, independent of what the provider's current internal version is.
Deprecation window, the committed minimum time a superseded version continues to be rendered and delivered before removal.
Delivery contract, the combined promise of envelope stability, payload shape, and versioning policy that a provider makes to every subscriber, whether or not it's written down.

Going deeper.
Compare how a couple of major webhook providers you already use (payment processors, source control platforms, chat platforms) structure their event payloads, check specifically whether they're thin or fat, and how they expose a version identifier in requests. Reading real provider docs will ground the abstract tradeoff table above in shapes you can inspect.
Look at how those same providers describe their deprecation policy for API/webhook versions, most publish a minimum support window. Compare wording; some are far more specific (fixed dates) than others (vague "advance notice").
If you've built a provider side already (lessons 7 9), go back and check: does your envelope currently carry a version field at all? If not, this is the moment to add one, it costs nothing before you have subscribers and is expensive to retrofit after.

Check yourself.
What's the difference between what "versioning" solves and what "thin vs fat" solves, why doesn't a version field fix a fat payload problem?
Why should the envelope be versioned far more conservatively than the payload body?
You rename a field to fix a typo (usre id becomes user id). Why is this a breaking change and not a safe bug fix, and what should you do instead?
Describe the role of a "transform layer" and why compatibility logic should live only there.
A subscriber complains their integration broke after your last deploy, but you didn't change the payload schema. What's the first thing you'd check, and why does per delivery version logging matter here?

Answers
Thin vs fat is an architectural decision about how much data rides in the payload and how tightly the event schema couples to the resource schema. Versioning is a policy for changing shape over time without breaking existing consumers. A version field on a fat payload doesn't shrink its coupling to the resource schema, it just means you now have to maintain multiple rendered versions of that large, frequently changing shape, which is more work than if you'd kept it thin in the first place.
The envelope carries the fields that signature verification, replay protection, and idempotency/dedup logic (lessons 3 5) all depend on. Changing it breaks that plumbing for every subscriber at once, regardless of whether they care about the business payload change, it's much higher blast radius than a payload version bump, which only affects subscribers who haven't migrated their parsing logic.
Renaming a field changes the wire shape that existing, correctly written subscriber code depends on, any subscriber reading usre id will now get undefined/missing data, exactly like any other breaking change, "typo" or not. It should ship as a new version (old version keeps emitting usre id via the transform layer, new version emits user id), not silently patched into the current version.
The transform layer is the single place that converts your canonical, current internal event representation into each historical wire version. Keeping it isolated means your core event generation code always deals with one clean shape, and all "how do we still look like v1" logic is contained, testable, and removable together when a version's deprecation window ends, instead of scattered branches rotting through your main pipeline.
Check the delivery log for which payload version was actually rendered for that subscriber's deliveries around the deploy, a version pinning bug (e.g., the pin not being enforced, or a subscriber accidentally migrated) is a common cause of "nothing changed on our end but it broke," and per delivery version logging is the fastest way to confirm or rule that out without guessing.

TL;DR.
A webhook payload is a public API contract the moment one subscriber depends on it, treat it with the same versioning discipline as a REST API, even though there's no URL to put in.
Thin vs fat is an architectural choice, not a versioning technique: thin (IDs only, callback required) keeps the event schema small and stable; fat (full resource embedded) is lower latency for subscribers but couples every resource field to your event schema forever.
Envelope vs payload: version them separately. The envelope (event ID, type, timestamp, signature) should almost never change once subscribers exist; the payload body can and should evolve under a real versioning policy.
Default to additive only evolution, new optional fields are always safe; only mint a new version for genuinely breaking changes (removal, type change, meaning change, restructuring).
Pick one version scheme (date based is the safest default), put it in the envelope, and build a transform layer that renders the canonical event into each historical version, keep compatibility logic there, not scattered through event generation.
Let subscribers pin a version at subscription time, and actually enforce that pin at send time, don't ship a dashboard toggle that doesn't affect the wire bytes.
Publish and honor a deprecation window; a version field with no retirement policy behind it isn't versioning, it's decoration.
Log the version used on every delivery, it's the first thing you'll need when a subscriber says "it broke and we didn't change anything."


Part 15. Debug.

Webhooks: Debugging at Staff Level.
Two untrusted parties, one unreliable network, and an acknowledgment that hides half the truth, a field guide to finding where a delivery actually died.

Webhook bugs are hard for a structural reason: the system spans two parties who don't trust each other, over a network that drops and reorders, split by a 2xx acknowledgment that deliberately hides everything happening behind it. The provider's "success" and the consumer's "success" are different events with a wall between them. A staff engineer debugs webhooks by knowing exactly where that wall is and refusing to reason across it without evidence.

How this layer fails.

The characteristic failure modes of webhooks, specifically:
The raw body mutation. Verification fails not because the crypto is wrong but because something between the wire and your HMAC call changed the raw body, a proxy re chunked it, a body parsing middleware parsed and re serialized the JSON (reordering keys, changing unicode escapes, dropping a trailing newline). The bytes the provider signed are no longer the bytes you're hashing.
The silent post ack drop. You return 200 in milliseconds (fast ack), then the real work fails, the enqueue never committed, the worker threw, the DLQ ate it, and nothing surfaces, because from the provider's view the delivery succeeded. Events vanish behind a wall of green status codes.
The self inflicted outage. Your endpoint returns 5xx or times out, the provider retries with backoff, the retries pile onto an already struggling endpoint, and eventually the circuit breaker disables the endpoint entirely. Deliveries "stop", because you knocked yourself offline.
The clock skew false replay. A host with drifted NTP rejects perfectly fresh events because the signed timestamp falls outside its freshness window. Legitimate traffic gets refused as a replay attack on some hosts and not others.
The duplicate that got through. At least once delivery sends the same event twice; your dedupe guard isn't atomic (check then act), two deliveries race through it, and a non idempotent side effect fires twice, a double charge, a double email.
The out of order clobber. Events arrive in a different sequence than they occurred (out of order delivery is normal, retries and parallel workers guarantee it), and a naive last writer wins update lets a stale event overwrite newer state.
The version drift. The provider evolved the payload schema (event versioning) and your parser, written for the old shape, now silently null reads a moved field or throws on a new required one.

The triage sequence, the first fifteen minutes.

Order matters because each step tells you which half of the system to stop looking at. Don't skip ahead.
Did it arrive? (Receive log / delivery log.) Look here first, always. If the request never hit your door, nothing in your code matters, you're chasing DNS, TLS, a load balancer, an SSRF allowlist, a firewall, or a subscription that's disabled or filtered. If it did arrive, you've eliminated the entire network and config half of the universe. This is the single highest value split you'll make.
What did we return? (Same logs, outbound side.) If it arrived, read the status you sent back. A 2xx means you accepted it, the bug is now entirely after the ack, in async processing, and you should stop reading verification code. A non 2xx means you rejected it, and the next step finds out where.
Where did we reject it? (Stage logs at the door.) Walk the pre ack pipeline in order: did verification fail (signature/timestamp), did parsing fail (malformed or new schema), or did a synchronous downstream call fail? Each has a different fix and you now know which one before theorizing.
If it was accepted but nothing happened, cross the wall. (Queue + DLQ + dedupe store.) Was work enqueued at all? Is it stuck? Did it land in the dead letter queue? Was the event ID recorded in the dedupe store and then skipped as a false duplicate? This is where fast ack systems hide their failures.

The reason for this exact order: arrival splits network/config from application, the ack status splits pre ack from post ack, and only inside the correct half do you spend time on stage level detail. Reversing the order, diving into signature math before confirming the request even arrived, is how engineers burn an afternoon on code that never ran.

Localizing the fault.

The webhook pipeline has one natural bisection point that no other system gives you for free: the 2xx acknowledgment. Everything before it is synchronous request handling, receive, verify, dedupe check, persist, enqueue. Everything after it is asynchronous, queue, worker, side effect. Your first cut is always: did the failure happen before or after the ack? The receive log's outbound status answers it in one glance and eliminates half the code.

Other cuts that halve the search space, specific to this domain:
One endpoint or all endpoints? A bug hitting every endpoint points at shared, global code, the verification routine, the parser, a deploy. A bug hitting one endpoint points at that endpoint's specific state: its per endpoint secret, its config, its subscription filter, or a circuit breaker that disabled just it.
One event type or all event types? All types failing is a transport, auth, or infrastructure problem. One type failing is almost always a schema problem, that event's payload shape changed (event versioning) or your handler for it has a bug. This cut instantly separates plumbing from parsing.
One delivery or a pattern? A single failed delivery among thousands of successes is usually transient (a timeout, a blip) and the retry will fix it, don't over invest. A sustained failure rate is systemic and worth a full investigation.
Does it verify through a tunnel but fail in prod? Route the provider at a localhost tunnel that bypasses your load balancer and middleware. If the exact same event verifies there and fails in prod, you've bisected the bug into the infrastructure the tunnel skipped, proxy, TLS terminator, or body parser, without reading a line of your own logic.

The hard bugs.

The raw body heisenbug. Signatures verify locally, verify in staging, then fail for some production payloads. The cause is almost always a middleware or proxy that parses and re serializes the JSON body before your HMAC sees it, and re serialization only diverges from the original for payloads with certain key orderings, unicode characters, or number formats, so it looks maddeningly nondeterministic. How to corner it: stop hashing the parsed then restringified body. Capture the exact bytes at the earliest possible point (a capture proxy, or raw body middleware configured to run before any JSON parser) and byte diff them against what your HMAC actually receives. The diff is the culprit layer. The fix is architectural, read the raw body once, before anything can touch it, and hash that.

The clock skew replay heisenbug. Replay rejections that hit intermittently, or only on certain hosts, or only after a host has been up for a while. NTP has drifted on one machine; its freshness window now rejects fresh events. How to corner it: log the signed timestamp minus server time delta as a metric. If a whole host's deltas have shifted off zero, it's the clock, not an attacker, a lone outlier far outside the window is a real replay. Fix the clock (NTP) and widen the window only if genuinely justified; a too tight window is fragile against normal network latency.

The dedupe race. Under load, the same event delivered twice gets processed twice despite a dedupe guard. Both deliveries run SELECT on the dedupe store, both find the ID absent, both proceed, a classic check then act race that only appears under concurrency, so it never reproduces in a single threaded test. How to corner it: stop trying to reproduce it by hand and reason about atomicity instead. Put a unique constraint on the event ID at the database and let the constraint violation be your duplicate signal, or use an atomic conditional write. The moment the check and record is a single atomic operation, the race is structurally impossible, you don't need to catch it, you need to remove the window.

The silent self inflicted outage. Deliveries stop and there are no errors, because nothing is arriving. Your endpoint started returning 5xx or timing out, the provider retried, retries amplified the load, and the circuit breaker disabled the endpoint. The absence of traffic is the symptom, which is exactly why it's missed, you can't see what isn't there. How to corner it: monitor for the absence of expected webhooks (a "no events in N minutes" alert) and check the provider's delivery log for a wall of 5xx/timeouts followed by disabling. The fix is to get the endpoint healthy, re enable it, and move real work behind a fast ack so a slow dependency can never again drag the endpoint under the delivery timeout.

The out of order clobber. A record shows stale data even though a newer event was clearly delivered. Two events for the same object arrived out of order, retries and parallel workers guarantee this, and last writer wins let the older one land last. How to corner it: reconstruct the true timeline from event timestamps or sequence numbers in your logs, and you'll see the older event's write committing after the newer one. The fix is to make writes order independent: apply updates conditionally on a version or timestamp the payload carries, so a stale event can't overwrite fresher state. Webhooks never promised ordering; the consumer has to not need it.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
"The signature algorithm is broken." It almost never is. HMAC is decades stable; the bug is virtually always the raw body being mutated before you hash it, or the wrong secret. Suspect the bytes, not the math.
"The provider stopped sending events." Frequently it's your endpoint that failed repeatedly and got auto disabled by the provider's circuit breaker. The silence is self inflicted. Check the delivery log before you blame them.
"The provider has a duplicate delivery bug." No, at least once delivery is the stated contract, and duplicates are guaranteed, not a defect. The bug is your non idempotent consumer. Fix the consumer, not the provider.
"The queue is delivering things out of order." Webhooks never guaranteed order in the first place; out of order delivery is the normal condition. Blaming the queue leads you to "fix" ordering instead of making your writes order independent, which is the real solution.
"The webhook handler is slow because of the network." Usually it's slow because you're doing real work, a database write, an email, an API call, synchronously inside the handler instead of behind a fast ack. The network is a scapegoat for a synchronous worker less design.
"Verification is blocking us, so the secret must be wrong." A request that's rejected before your code runs, never appearing in your receive log, is a TLS, SSRF allowlist, WAF, or firewall block, not a signature problem. Confirm arrival before touching the secret.

When to stop debugging.

There is a moment in a live webhook incident where continuing to root cause is the wrong call, and a staff engineer recognizes it: when events are actively being lost or the endpoint is melting down, stabilize first and diagnose from evidence later. Webhooks are unusually forgiving here, the delivery guarantee is your safety net. Because delivery is at least once with retries and a dead letter queue, an event you can't process right now is usually still recoverable later, as long as you don't drop it on the floor.

So the mitigation first moves are:
Stop the bleeding at the door. If a retry storm is drowning your endpoint, get back to a fast ack immediately, accept the POST, durably persist the raw body and headers keyed by event ID, return 2xx, and process nothing inline. A dead simple "buffer everything to durable storage and ack" handler ends the storm and loses zero events, buying you time to fix the real processing offline.
Roll back before you debug. If a deploy broke verification or parsing, revert it rather than debugging forward in production. A verification bug that's rejecting live events is losing data every second; the fastest way to stop the loss is the previous known good version, and you root cause the bad one at your leisure.
Re enable, then investigate. If the endpoint was auto disabled, get it healthy and re enabled so new events flow, then work the backlog from the delivery log and dead letter queue.

And while you stabilize, preserve evidence, this is what separates a clean recovery from a second incident:
Snapshot the raw bytes, headers, signature, and receive time of the failing deliveries to durable storage before you start changing config or secrets. Signatures are computed over exact bytes; mutate the environment and the failure becomes unreproducible forever.
Note the provider's delivery IDs and attempt timestamps for the affected window, so you can later confirm exactly what was and wasn't delivered.
Snapshot the dead letter queue contents before replaying, so a botched manual replay doesn't destroy the record of what failed.

The judgment call: root cause when the system is stable and events are safe; mitigate when they aren't. The delivery guarantee means you rarely have to trade the two off, stabilize, preserve, then find the bug.

See also.
Tools, the instrument panel: which tool answers which question, and its blind spot.
Concepts, the route up, the 10 rung ladder from receiving your first POST to owning delivery contracts.
Rung 6, Fast Ack, Async Processing, the ack wall this whole playbook bisects on.
Rung 4, Rejecting Replays, freshness windows and the clock skew failure mode.
Message Queues, the back room where post ack work lives and dies.
Resilience & Failure Handling, retries, backoff, circuit breakers, and dead letters as a general discipline.
Incident Response, the mitigate first, preserve evidence muscle applied to any outage.


Part 16. Tools.

Webhooks: Tools.
The staff engineer's instrument panel for events you can't trust and deliveries you can't guarantee, what each instrument tells you, and the one thing it never can.

Webhooks are two hard problems wearing one word: on the consumer side you receive requests from a party you don't control and can't trust, and on the provider side you push requests to endpoints you don't control and can't rely on. Almost every webhook instrument exists to answer one of two questions, "what exactly crossed the wire?" and "where in the pipeline did this delivery die?" The tutorials show you these tools once, happy path. This page is how a staff engineer actually reaches for them when a delivery is on fire.

The toolbox at a glance.

Core tools, deeply.

The delivery log (provider side).

What it is. Every serious webhook provider keeps a per delivery record: the event ID, the target endpoint, each delivery attempt with its timestamp, the HTTP status you returned (or the timeout), and often the response body you sent back. It is the provider's ground truth about what left their system and what came back.

How a staff engineer uses it. Not to confirm "it was sent", to read the shape of the failure. One attempt with a 2xx means the provider believes it succeeded; if you didn't process it, the bug is entirely on your side of the ack. A cluster of attempts climbing through a backoff curve (1s, 2s, 4s.) with 5xx or timeout responses tells you your endpoint was reachable but unhealthy, and warns you an endpoint disabling circuit breaker is about to trip. Zero attempts means the event never matched a subscription, or the endpoint was already disabled. You read the log to decide which side owns the bug before you write a single line of code.

Power move. When a consumer swears "you never sent it," pull the delivery log, read them the attempt timestamps and the exact status codes their server returned. Nine times out of ten the log shows your attempts hitting a wall of 500s or timeouts, which means their endpoint failed and their provider (you) correctly retried, then disabled. The log converts a finger pointing call into a five minute fix.

Blind spot. The delivery log records what the provider saw, the status code came back, the connection closed. It cannot tell you what the consumer did with the payload after returning 200. Every fast ack architecture deliberately returns 2xx before doing the real work, so a wall of green 200s in the delivery log is fully consistent with the consumer silently dropping every event on the floor after the ack. The log's green does not mean the work happened.

The receive log at the door (consumer side).

What it is. Your own structured log line written the instant a request hits your endpoint, before verification, before parsing, before any business logic. It records that a POST arrived, from where, with which signature and timestamp headers, and, on the way out, exactly what status you returned.

How a staff engineer uses it. This is the tool that separates "the provider isn't sending" from "we're rejecting silently." If a request never appears here, the problem is upstream of your code entirely: DNS, TLS, a load balancer, an SSRF allowlist, a firewall, or a disabled subscription. If it appears but you returned a non 2xx, the problem is yours and the log tells you which stage rejected it. The discipline that pays off: log at the door, before the body parser can throw and bury the evidence in a framework 400 you never see.

Power move. Capture and durably persist the raw body and the signature headers at the door on every request, keyed by event ID, especially on failures. When a verification bug surfaces, you replay against the exact bytes that failed instead of trying to reproduce them. This single habit turns most "impossible, works on my machine" signature bugs into a two minute recompute.

Blind spot. The door log sees the request as your application received it, which is after any proxy, TLS terminator, or body parsing middleware in front of you has had its hands on the bytes. If a reverse proxy re chunked the body or a middleware parsed and re serialized the JSON, the "raw" body you log may already differ from what the provider signed. The door is early, but it is not the wire.

The tunnel to localhost.

What it is. A tool like ngrok that gives your laptop a public HTTPS URL and forwards real inbound requests to a local port, so a real provider can deliver a real, real signed event straight to code running under your debugger.

How a staff engineer uses it. To close the gap between synthetic test payloads and reality. Hand rolled test fixtures are exactly where raw body and encoding bugs hide, because you serialize them the way your code expects. A genuine delivery through a tunnel carries the provider's real byte ordering, real unicode escaping, real headers, and a real signature over all of it. You use it to reproduce the one thing fixtures can't: the provider's actual serialization.

Power move. Set a breakpoint before verification and inspect the request object live while a real signed event is paused mid flight. You can compare the bytes you're about to hash against the signature header in the same debugger frame, the fastest way to catch a middleware that mutated the body before you got it.

Blind spot. The tunnel is not your production ingress. It bypasses your real load balancer, TLS terminator, WAF, and body parsing middleware stack, the exact machinery most likely to be corrupting the raw body in prod. A signature that verifies perfectly through the tunnel and fails in production is diagnostic, not contradictory: it just proved the bug lives in the infrastructure the tunnel skipped.

The capture proxy / request inspector.

What it is. A man in the middle capture (mitmproxy) or a hosted request inspection endpoint that records the complete HTTP request, every header and the body's exact bytes, as it appeared on the wire, independent of your application.

How a staff engineer uses it. As the arbiter when your code and the provider disagree about what was sent. Because HMAC signatures are computed over the exact raw body, a single re ordered JSON key, a changed unicode escape, or a stripped trailing newline breaks verification while the payload still looks "the same" to human eyes. The inspector shows you the bytes your own stack may already have mangled by the time your handler runs. You point the provider's subscription at the inspector, trigger the event, and read the ground truth.

Power move. Byte diff the inspector's captured body against the body your handler logged at the door. Where they diverge is precisely the layer that broke your signature, proxy, terminator, or middleware, and you've localized an infuriating bug to one hop without touching crypto at all.

Blind spot. An inspector proves what was received at that URL. It cannot verify the signature is valid, only your secret can do that, and it cannot tell you whether the provider signed the pre TLS or post TLS bytes if a terminator sits between them. It shows you the bytes; it does not adjudicate the math.

The dedupe store as a read surface.

What it is. The dedupe store, the table or cache of seen event IDs and idempotency keys, read as an investigative surface rather than written to as a guard.

How a staff engineer uses it. When something "ran twice," you query the store for that event ID. Present with an earlier timestamp means your dedupe guard saw the duplicate and something processed it anyway, a race, or a check then act that isn't atomic. Absent means the guard never recorded the first delivery, you're writing to the store after the side effect instead of before, so a crash between them loses the record. Which of the two you see points at completely different fixes.

Power move. Add a unique constraint on the event ID at the database level and let a constraint violation be your duplicate detector, instead of a SELECT then INSERT. The store stops being a thing you can lose a race against, the database serializes it for you, and the read surface now shows you real collisions instead of phantom ones.

Blind spot. The dedupe store knows an ID was seen; it does not know whether the downstream side effect actually completed idempotently. An event marked "seen" whose worker died mid write leaves the store confidently claiming "handled" over a half finished job. Dedupe protects against repeats, not against partial failure.

The queue and dead letter store as read surfaces.

What it is. Your message queue, its worker lag, and the dead letter queue, inspected to trace what happened to work after the fast ack.

How a staff engineer uses it. The 2xx ack is a wall: everything before it is request handling, everything after is asynchronous processing, and these surfaces are your only window into the second half. Growing queue depth means workers can't keep up. Items in the DLQ mean processing failed repeatedly and gave up, and if nothing is watching the DLQ, those are events you've silently lost. You read depth, age, and DLQ arrivals to know whether the "back room" is keeping up with the "front door."

Power move. Alert on DLQ arrival rate and on the age of the oldest un acked message, not just on queue depth. Depth is noisy and self corrects; a nonzero DLQ arrival rate is always a real, silent failure that no one is otherwise going to notice until a customer does.

Blind spot. These surfaces see work that was successfully enqueued. If your fast ack handler returned 200 but crashed before the enqueue committed, or enqueued to the wrong topic, the event vanishes into the gap between ack and queue, and the queue has no idea it ever existed. The queue can't report on messages it never received.

The clock / NTP check.

What it is. A plain check of how far the receiving host's clock has drifted from real time, and the delta between "now" and the signed timestamp in the payload.

How a staff engineer uses it. Replay rejection leans on a freshness window: a signed timestamp older than N minutes is refused as a possible replay attack. That logic silently assumes both clocks agree. When legitimate traffic gets rejected on some hosts, or intermittently, you check clock skew before you touch the verification code, a host whose NTP has drifted a few minutes will reject perfectly fresh events, and it'll look like a signature or provider bug.

Power move. Log the signed timestamp minus server time delta on every request as a metric. A histogram of that delta instantly separates a clock problem (a whole host's deltas shifted off zero) from an actual replay (a lone outlier far outside the window), and it's the first graph you'll wish you had when replay rejections spike.

Blind spot. The clock check confirms time agrees; it says nothing about whether the timestamp was signed, an attacker who can forge the timestamp but not the signature is caught by the HMAC, not the clock, and vice versa. Freshness and authenticity are two different guarantees; this tool only speaks to one.

Choosing under pressure.
"A webhook isn't working" (consumer side). Receive log first, did it even arrive? Arrival vs. no arrival splits the entire problem space in half before you form a single theory. Only then look at the status you returned.
"Signature verification is failing." Capture proxy or door logged raw body first, not the crypto. In the overwhelming majority of cases the HMAC math is fine and something mutated the raw body. Recompute against the exact captured bytes before you suspect the algorithm or the secret.
"We processed the event twice." Dedupe store first, was the duplicate seen and ignored, or never recorded? That single query tells you whether you're fighting a race (make the write atomic) or a missing guard (record before the side effect, not after).
"The provider stopped sending" (as a consumer) / "deliveries dried up" (as a provider). Delivery log first. Either you'll see attempts hammering a wall of 5xx (your endpoint failed and got auto disabled by the circuit breaker, your fault) or zero attempts (subscription, allowlist, or filter problem). Don't assume silence means the other side is broken.

Setup that pays rent.

The incident is not the time to add logging. Instrument these before you need them, because every one of them is something you cannot reconstruct after the fact:
Durably capture the raw body, headers, signature, and receive time of every inbound webhook, keyed by event ID, including and especially failures. This is the single highest leverage investment. Signatures are computed over exact bytes; if you didn't save the bytes, a verification bug is unreproducible. Save them and it's a two minute recompute.
Log the signed timestamp vs server clock delta as a metric on every request. Costs nothing at steady state, and it's the graph that turns a baffling intermittent replay rejection into an obvious NTP problem.
Alert on DLQ arrival rate and oldest message age, not just queue depth. A silent dead letter is the classic way to lose events for weeks. Make arrivals page someone.
Emit and log the event ID and event type at the door, so every downstream log line, verification, dedupe, enqueue, worker, can be grepped by event ID into a single timeline. Correlating a delivery across the ack boundary is nearly impossible without a shared key threaded through from the first millisecond.
On the provider side, keep the per delivery log queryable by both endpoint and event ID, and expose it to consumers. The delivery observability you give consumers is the difference between "open a support ticket" and "they self serve the diagnosis", and it's the same log you'll need during an outage.
Know your provider's delivery timeout and put a hard latency budget on your handler well under it. If in handler work can approach the delivery timeout, you're one slow dependency away from a retry storm. Decide the budget in calm times; you won't get to during the storm.

For the failure modes these instruments help you corner, see the debugging playbook. For the vocabulary, raw body, freshness window, fast ack, dead letter queue, see the dictionary and the concepts ladder.


Part 17. Dictionary.

Webhooks, Dictionary.

2xx acknowledgment, An HTTP response in the 200 299 range that the receiving endpoint sends back to tell the provider "I got this delivery." The provider treats a 2xx as success and stops retrying that attempt.

async processing, Doing the actual work (updating a database, sending an email, etc.) after the webhook has already been acknowledged, usually via a queue and a separate worker, so the slow part doesn't hold up the HTTP response.

at least once delivery, The delivery guarantee most webhook providers offer: an event will be delivered one or more times, never zero (barring permanent failure), but the same event may arrive twice. Consumers must be built to tolerate duplicates.

at most once delivery, A weaker guarantee where an event is delivered zero or one times, if delivery fails, it's simply lost. Rare for webhooks because providers usually prefer duplicates over silent loss.

callback URL, The URL a consumer registers with a provider as the destination for event notifications; the provider POSTs to this URL whenever a subscribed event occurs.

circuit breaker, A pattern where the provider stops sending requests to an endpoint after it fails repeatedly, to avoid wasting resources hammering a dead or broken receiver, instead of retrying forever at full volume.

consumer, The system receiving webhook events; it exposes an endpoint, verifies each incoming request, and processes the event.

constant time comparison, A way of comparing two secret values (like a computed signature vs. the one in the request) that takes the same amount of time regardless of where the strings first differ, so an attacker can't use response time differences to guess the secret byte by byte.

dead letter queue, A holding area for events that failed delivery (provider side) or failed processing (consumer side) after exhausting retries, so they aren't silently dropped and can be inspected or replayed later.

dedupe store, The storage (e.g., a database table or cache) that holds seen event IDs or idempotency keys, used to check "have I already processed this?" before doing work.

deduplication, The act of detecting and discarding/ignoring a webhook event that has already been processed, using its event ID or idempotency key, so at least once delivery doesn't cause the same action to happen twice.

delivery attempt, A single HTTP request the provider makes to try to deliver one event to one endpoint; a given event may have multiple delivery attempts if earlier ones fail.

delivery log, A record of every delivery attempt for every event, including timestamps, response codes, and response bodies, kept by the provider so both sides can debug delivery problems.

delivery observability, The overall ability to see what's happening with webhook deliveries, success rates, latencies, failure reasons, retry counts, per endpoint health, typically surfaced via dashboards or logs on the provider side.

delivery timeout, The maximum time the provider waits for a response before treating the attempt as failed and moving on to retry logic, even if the endpoint might still be processing.

endpoint, The consumer's HTTP server address (the callback URL) that receives webhook POST requests.

endpoint disabling, A provider automatically turning off (pausing) deliveries to an endpoint that has been failing consistently, usually after a circuit breaker threshold, until the owner fixes it and re enables it.

event, A single occurrence in the provider's system (e.g., "invoice.paid") that triggers a webhook notification.

event carried state transfer, A pattern (fat payload) where the event itself carries enough state that the consumer never needs to call back to the provider's API to get more information, the notification IS the data.

event ID, A unique identifier assigned to each event, used by consumers to detect duplicate deliveries and by providers to track delivery status.

event type, A label categorizing what kind of event occurred (e.g., "user.created", "payment.failed"), used by consumers to route the payload to the right handler and by subscriptions to filter which events to receive.

event versioning, Tagging events with a schema version so providers can evolve payload structure over time without silently breaking consumers that expect the old shape.

exactly once delivery, A guarantee that an event is delivered and processed exactly one time, no duplicates and no loss. Essentially unachievable over an unreliable network for true delivery; in practice "exactly once processing" is faked by combining at least once delivery with idempotent consumers.

exponential backoff, A retry strategy where the wait time between retry attempts grows exponentially (e.g., 1s, 2s, 4s, 8s.) so a struggling endpoint isn't bombarded with immediate retries.

fan out, A provider delivering the same event to many subscribed endpoints (one event, many consumers), or a consumer distributing one received event to multiple internal handlers.

fast ack, The practice of a consumer's endpoint responding with a 2xx as fast as possible, before doing real processing, so the provider doesn't retry unnecessarily and the connection doesn't time out.

fat payload, A webhook payload that includes the full object/resource data relevant to the event, not just an identifier, so the consumer doesn't need to make a follow up API call.

freshness window, The maximum age a signed timestamp is allowed to have for a request to be accepted; requests with a timestamp older (or newer) than this window are rejected as potential replays.

HMAC (Hash based Message Authentication Code), A cryptographic algorithm that combines a secret key with the request payload to produce a signature, letting the receiver verify both that the payload wasn't tampered with and that it came from someone who knows the shared secret.

HTTP POST, The HTTP method almost universally used to deliver webhooks, since it carries a request body (the event payload) to a specified URL.

idempotency, A property of an operation where performing it multiple times has the same effect as performing it once, so re processing a duplicate webhook event doesn't cause duplicate side effects (like double charging a customer).

idempotency key, A unique value (often the event ID) that a consumer uses to guarantee an operation is applied at most once, by checking/recording the key before executing the operation.

jitter, A small random amount of time added to retry delays (on top of exponential backoff) so that many failed deliveries retrying at once don't all hit the endpoint at the exact same moment.

manual replay, A tool or workflow that lets an operator re trigger delivery of a specific past event (often one that landed in a dead letter queue) on demand, after a bug is fixed or an outage resolves.

message queue, An intermediary system (e.g., SQS, RabbitMQ) that a consumer's fast ack endpoint drops the event into, so a separate worker can process it asynchronously without the provider waiting.

nonce, A random, single use value included in a request specifically to prevent replay, since it's never reused, a captured request replayed later can be detected and rejected.

non 2xx retry signal, Any response status outside 200 299 (or no response at all/timeout), which tells the provider the delivery attempt failed and should be retried according to its retry policy.

ordering guarantee, A promise (or lack thereof) about whether events will arrive at the consumer in the same order they occurred; most webhook systems offer none, so consumers can't assume event N arrives before event N+1.

out of order delivery, When events arrive at the consumer in a different sequence than they were generated, typically because of retries, parallel delivery workers, or network variance, a normal condition consumers must design for.

payload, The body of the webhook HTTP request; the actual data describing the event, usually JSON.

per endpoint secret, A distinct signing secret issued for each registered callback URL/subscription, so compromising one integration's secret doesn't compromise others.

provider, The system sending webhook events; it owns the events, signs and delivers requests, and manages retries.

push vs. poll, Two ways to learn about changes in another system: push (webhooks) means the provider proactively notifies the consumer when something happens; poll means the consumer repeatedly asks "anything new?" Webhooks trade constant polling overhead for the provider needing reliable outbound delivery.

raw body, The exact, unparsed bytes of the incoming request body, which must be used (not a re serialized/re parsed version) when computing a signature for verification, since even whitespace differences change the hash.

replay attack, An attack where a previously valid, captured webhook request is resent later to trick the consumer into processing it again, exploiting the fact that a valid signature alone doesn't prove the request is new.

retry, A provider re attempting delivery of an event after a previous attempt failed (non 2xx or timeout).

retry budget, The overall cap on how many retry attempts (or how much total time) a provider will spend trying to deliver a single event before giving up and routing it to a dead letter queue.

reverse API, An informal way of describing webhooks: instead of the consumer calling the provider's API to ask for data, the provider calls the consumer's endpoint to push data, the API call direction is reversed.

secret rotation, The process of periodically replacing a signing secret with a new one, ideally with a grace period where both old and new secrets are accepted, to limit the damage if a secret leaks.

seen ID set, The set of event IDs (or idempotency keys) a consumer has already processed, checked on each incoming event to decide whether to skip it as a duplicate.

shared signing secret, The secret key known to both provider and consumer, used to generate and verify HMAC signatures on webhook requests.

signature, The HMAC (or similar) value computed over a request's payload (and often a timestamp) using the shared secret, sent along with the request so the receiver can verify authenticity and integrity.

signed timestamp, A timestamp included in the payload and covered by the signature, used together with a freshness window to detect and reject replayed requests.

SSRF allowlist, A restriction on which URLs/IP ranges a provider will accept as callback URLs (and actually deliver to), preventing the webhook registration feature from being abused to make the provider's servers send requests to internal/private network addresses (server side request forgery).

thin payload, A webhook payload that contains only minimal information, typically an event type and an ID, requiring the consumer to call back to the provider's API to fetch full details.

TLS, Transport Layer Security; the encryption protocol (HTTPS) that webhook deliveries should always use so payloads and signatures can't be read or tampered with in transit.

webhook, An HTTP callback: a provider sends an HTTP POST request to a consumer registered URL whenever a specific event occurs, notifying the consumer in near real time rather than making it poll for changes.

webhook subscription, The registration record tying a specific consumer endpoint (callback URL) to a set of event types they want to receive, along with its own signing secret and delivery settings.

worker, The process that pulls events off a message queue and performs the actual (often slow) processing after a webhook endpoint has already fast acked the delivery.
