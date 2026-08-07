# Receiving Your First Webhook
> Stand up an endpoint that accepts the POST, parses the body, and returns 200 fast — the non-2xx you send back is the only language you have for talking back to the provider.

**Tier:** 2/10 - Receiving the POST | **Lesson handle:** `receiving-your-first-webhook`

## Intuition

You already know how to build an endpoint that serves a client. This is the mirror image: you're building an endpoint that gets called by a *server* you don't control, on a schedule you don't control, with a payload you didn't ask for at that exact moment.

The mental model that trips people up: they treat the webhook handler like a normal REST endpoint that happens to receive POSTs instead of sending them. It's not. A REST endpoint is called by a client who's waiting on the response and will retry (or not) however it likes, on infrastructure you don't have to think about. A webhook endpoint is called by a *provider's delivery system* — a piece of infrastructure with its own retry policy, its own timeout, its own opinion about what your response means. Your response isn't just data going back to a caller. It's a signal that gets fed into a state machine on their side: "delivered" or "retry this."

That's the whole lesson in one sentence: **your HTTP status code is a control signal, not just a courtesy.** Get that right and everything downstream (retries, duplicates, ordering — lessons 4-6) gets easier. Get it wrong and you'll spend weeks debugging "missing" events that were actually delivered three times and silently dropped, or fighting a provider who thinks your server is down when it's actually just slow.

## What's actually happening

When a provider (say, a payments platform, a Git host, or a CRM) fires a webhook, here's the round trip:

1. Something happens on their side (a charge succeeds, a PR is opened, a contact is updated).
2. Their delivery system builds an event payload and issues an HTTP POST to the URL you registered.
3. It waits for your response, but only for a short window — commonly single-digit seconds, though the exact number varies by provider and you should always check their docs rather than assume.
4. If it gets a 2xx status code inside that window, it marks the delivery **succeeded** and moves on.
5. If it gets anything else — a 4xx, a 5xx, a timeout, a connection refused, a redirect it doesn't want to follow — it marks the delivery **failed**, and (depending on the provider) may schedule a retry.

The critical detail: step 3 has a clock on it. If your handler does real work before responding — validates a signature, writes to a database, kicks off an email, calls another API — and any of that is slow, you eat the timeout, the provider marks it failed, and now you're on their retry queue for an event you actually processed successfully. You did the work AND you're about to get it sent to you again. That's the seed of the duplicate-processing problem this whole guide eventually has to solve (lesson 5), and it starts right here, at the first endpoint you ever stand up.

For lesson 2 specifically, we're not yet verifying signatures (lesson 3) or deduping (lesson 5) — we're building the minimal correct shape: **accept, parse, log, ack.** But we build it so that adding those later steps doesn't require ripping anything out.

```mermaid
sequenceDiagram
    participant P as Provider's delivery system
    participant Y as Your endpoint
    participant L as Your log/store

    P->>Y: POST /webhooks/provider (event payload)
    activate Y
    Y->>L: persist raw body + headers
    Y-->>P: 200 OK (fast, before real work)
    deactivate Y
    Note over Y: Real processing happens<br/>after the response is sent
    P->>P: mark delivery "succeeded"
```
**The 200 you send back is a receipt for the provider's records, not a confirmation that you finished your work — decouple them.**

Notice what's *not* in that diagram: your business logic. That's deliberate, and it's the seed of lesson 6 (fast-ack, async processing). For lesson 2, "real processing" can just mean logging the payload to console or a file — the point right now is nailing the accept/parse/ack shape, not building the queue yet.

## The workflow (copy this)

This is stack-agnostic; substitute your framework's syntax but keep the shape.

**1. Pick the route and method.** POST only. Most providers document the exact path they'll hit (or let you configure it in their dashboard) — use that, don't improvise a different verb or path.

**2. Read the body as raw bytes/text first, before any JSON parsing.**

This is the one instruction in this lesson that's easy to skip and expensive to have skipped. Most web frameworks auto-parse JSON bodies for you and hand you a parsed object. That's convenient for regular APIs and a trap for webhooks, because lesson 3 needs the **exact raw bytes** of the body to verify an HMAC signature — and `JSON.parse(raw)` followed by `JSON.stringify(parsed)` does **not** reliably reproduce the original bytes (key ordering, whitespace, number formatting, and unicode escaping can all shift). If you only ever capture the parsed object, you've thrown away the one thing signature verification needs.

So even though lesson 2 doesn't verify anything yet, build the habit now: capture `raw_body` first, then parse a JSON copy from it for your own use.

```
route: POST /webhooks/{provider}

handler(request):
    raw_body = request.raw_bytes()        # capture before parsing
    headers  = request.headers()          # keep these too — signatures live here later
    try:
        payload = json_parse(raw_body)
    except ParseError:
        respond(400, "invalid json")
        return

    persist_delivery(raw_body, headers, received_at=now())

    respond(200, "ok")

    # anything past this point is "extra credit" for lesson 2 —
    # real async dispatch is lesson 6
    log("received event", payload.get("id"), payload.get("type"))
```

**3. Persist before you acknowledge, acknowledge before you process.** Even at this early stage, write the raw payload somewhere durable (a table, a file, a queue) *before* returning 200. If you ack first and then crash before persisting, you've told the provider "got it" about an event you don't actually have — and depending on the provider, that might be the only copy you ever get, since most providers only replay failed deliveries, not successful ones.

**4. Return 2xx only when you've actually accepted the delivery.** 200 or 202 are the conventional choices — 202 ("accepted, not yet processed") is arguably the more honest status code for a fast-ack pattern, but plenty of providers just check for any 2xx, so 200 is the safe default unless a specific provider's docs say otherwise.

**5. Return a real error code when something is actually wrong**, and understand what each range tells the provider:

| Status you return | What it tells the provider | What it means for you |
|---|---|---|
| `2xx` | Delivery succeeded | Provider stops retrying this delivery |
| `4xx` (e.g. 400, 404, 410) | Client-side rejection — "don't retry this the same way" | Most providers do NOT retry on 4xx (some treat 429 specially — see below); if you meant "try again later," you sent the wrong code |
| `429` | Rate limited | Well-behaved providers back off and retry later; not all treat it specially — check provider docs |
| `5xx` | Your server failed | Most providers WILL retry — this is the "yes, please resend" signal |
| timeout / connection refused | Indistinguishable from "server down" | Treated like a 5xx — retried |

> **Common misconception:** "I should return a 4xx if the payload looks malformed, and a 200 for everything else so I don't get spammed with retries." This inverts the contract. A 4xx says "this specific delivery is permanently wrong, don't resend it as-is" — appropriate for genuinely unparseable garbage. But if *your* database is down and you can't persist the event, that's a 5xx (or a timeout) — you want the retry. Meanwhile, silently returning 200 for events you failed to process is the fastest way to lose data forever, because most providers treat a 2xx as "never speak of this delivery again."

**6. Confirm receipt end-to-end before moving on.** Use the provider's dashboard/CLI to send a test event (most webhook providers offer this — "send test webhook" buttons or a CLI replay tool), or use a generic tool like `curl` / Postman to POST a synthetic payload shaped like their docs. Check three things: your endpoint returned 2xx, the raw body you stored matches byte-for-byte what was sent, and the provider's dashboard shows the delivery as succeeded, not just that your server logged something.

## Produce the artifact

Build a minimal receiving endpoint and prove it round-trips correctly. Concretely:

1. **Stand up the route** in whatever stack you're using — Express, Flask, a serverless function, whatever. Keep it to the shape above: raw-body capture → parse → persist → respond.
2. **Log three things per request**: the raw body (or its length + a hash, if you don't want to store full payloads yet), the headers, and the timestamp received. You'll need headers in lesson 3, so start capturing them now even though you're not using them yet.
3. **Deliberately send it a malformed payload** (truncated JSON, empty body) and confirm it returns 400, not a 500 crash or a silent 200.
4. **Deliberately make your persistence step fail** (point it at a database that's down, or just throw inside `persist_delivery`) and confirm your handler returns 5xx, not 200. This is the check that catches the "ack before you're sure" bug before it ships.
5. **Send a real test event** from an actual provider's test-webhook feature (Stripe CLI, GitHub's "redeliver" button, etc. — pick whichever provider you're actually integrating with) and confirm end-to-end: their dashboard shows success, your log shows the exact payload.

You now have a receiving endpoint that's honest about what it did — which is the only property lesson 3 (signature verification) and lesson 5 (dedup) can be built on top of.

## Pitfalls

- **Auto-parsing middleware eating your raw body.** Frameworks that parse JSON globally (e.g. a body-parser applied at the app level) often don't expose the pre-parse bytes by default. You may need a raw-body middleware scoped to just the webhook route, applied *before* the JSON parser. Check this explicitly — it's invisible until lesson 3 breaks mysteriously.
- **Doing slow work before responding.** Calling out to a third API, writing to a slow store, or waiting on an email send, all before your `respond(200)` line — this is exactly what causes provider-side timeouts and the failed-but-actually-succeeded double-delivery problem. If you can't finish fast, persist and ack, then do the slow part after (formalized in lesson 6).
- **Treating "returns 2xx" and "processed successfully" as the same event.** They're not, and conflating them is the root cause of most webhook bugs in production. Your ack is about *receipt*, not *completion*.
- **Silently swallowing errors and returning 200 anyway.** Written by someone trying to stop retry noise. It works — until it's silently eating real failures and you find out weeks later that a whole class of events never got processed and can never be recovered, because the provider thinks they succeeded.
- **Not handling duplicate/redundant test deliveries during setup.** If you're re-sending the same test event repeatedly while debugging, you'll see it land in your logs multiple times — resist the urge to "fix" this now by deduping. That's a real problem, but it's lesson 5's problem, with real design tradeoffs (what's the dedup key, how long do you retain seen IDs). Solving it ad hoc here creates code you'll rip out.
- **Assuming the endpoint is public and unauthenticated is fine "for now."** It might be fine for lesson 2's scope, but say explicitly to yourself that you have an open POST endpoint accepting arbitrary payloads from the internet until lesson 3 closes that hole. Don't let "for now" quietly become "in production."
- **Not checking the provider's actual timeout and retry docs.** Every provider is different — how long they wait before treating your response as a timeout, whether they retry on 429, how many retries they attempt (that's lesson 8's territory) all vary. Don't assume; read the specific provider's webhook documentation before you ship.

## Terms used

- **Delivery** — one attempt by the provider to send one event to your endpoint. A single event can have multiple deliveries if earlier attempts failed and were retried.
- **Ack (acknowledge)** — returning a 2xx response, telling the provider's delivery system "I have this, stop retrying it."
- **Raw body** — the exact, unparsed bytes of the HTTP request body, as sent over the wire. Needed verbatim for signature verification (lesson 3) because parsing-then-reserializing can change the bytes.
- **Idempotent** — an operation that produces the same result no matter how many times it's applied. Not the focus of this lesson, but the reason persisting *before* acking matters: you want "received twice, stored once" to be possible later.
- **2xx / 4xx / 5xx** — HTTP status code classes. 2xx = success, 4xx = client-caused error (don't retry as-is), 5xx = server-caused error (safe to retry). Webhook providers lean on this classification to decide retry behavior, so returning the "wrong class" of code miscommunicates what happened.
- **Fast-ack** — the pattern of responding quickly after minimal work (persist only), deferring real processing to happen afterward. Introduced here, formalized in lesson 6.

## Going deeper

- Read the actual webhook documentation for whichever provider you're integrating with first — specifically their sections on delivery timeout, retry schedule, and what status codes they treat specially. This varies enough between providers (some retry on any non-2xx, some only on 5xx, some have unique rules for 429) that guessing from a generic guide like this one will get details wrong for your specific case.
- Look at how your framework exposes (or hides) the raw request body. This is worth verifying in isolation, with a quick test route, before you build the real handler — it's a five-minute check that saves a confusing debugging session in lesson 3.
- If your provider offers a CLI-based webhook forwarder/tester (several major payment and dev-tool platforms do), use it during development instead of exposing a real public URL. It gives you fast local iteration without needing a tunnel or a deployed endpoint.

## Check yourself

<details>
<summary>Answers</summary>

1. **Q: Why does it matter that you capture the raw body before your framework parses it as JSON?**
   A: Because signature verification (lesson 3) needs the exact bytes the provider signed. Parsing to an object and re-serializing can change whitespace, key order, or number formatting, producing bytes that no longer match the signature — even though the "meaning" of the payload is identical.

2. **Q: A provider's delivery system got a 500 back from your endpoint. What does it most likely do next, and why is that actually the outcome you want in this case?**
   A: It treats the delivery as failed and, per its retry policy, will typically retry. That's what you want if the 500 happened because your persistence step failed — you genuinely didn't receive the event successfully, so you want another shot at it rather than silently losing it.

3. **Q: What's wrong with returning 200 even when your handler failed to persist the event, just to "keep the provider happy" and avoid retry noise?**
   A: A 2xx tells the provider the delivery succeeded, so it stops retrying and, for most providers, won't resend that event again. If you didn't actually store it, you've now lost that event permanently — the outward appearance of a clean integration is hiding real data loss.

4. **Q: Why shouldn't you do real processing (calling other APIs, sending emails, etc.) before sending your response?**
   A: The provider's delivery system waits only a short window for a response. Slow work risks a timeout, which the provider treats as a failure and retries — even if your processing actually succeeded — leading to duplicate work on the next attempt. It also just means the provider's request pipeline is now waiting on your slowest downstream dependency.

5. **Q: What's the difference between "the endpoint returned 2xx" and "the event was processed successfully," and why does this lesson insist on keeping them separate?**
   A: 2xx means "the provider's delivery system can stop tracking this delivery." "Processed successfully" means your business logic actually ran to completion. Conflating them means you either ack before you're sure you've captured the event (risking silent loss) or you delay your ack until real processing finishes (risking provider-side timeouts). Keeping them separate is what makes the fast-ack pattern in lesson 6 possible.

</details>

## TL;DR

- Webhook endpoints are POST handlers called by a provider's delivery system, not by a normal client — your response status is a retry-control signal, not just data.
- Capture the raw, unparsed request body (and headers) before doing anything else — you can't recover it later, and lesson 3's signature check depends on the exact bytes.
- Persist the delivery *before* you acknowledge it; acknowledge *before* you do real processing.
- 2xx = "stop retrying, I've got it." 4xx = "don't retry this as-is, something about the request itself is wrong." 5xx / timeout = "please retry, something failed on my end."
- Never return 2xx for an event you failed to durably capture — that's the most common way webhook integrations silently lose data.
- Don't do slow work before responding; slow responses cause provider-side timeouts that trigger unwanted retries of events you actually handled.
- Verify end-to-end using the provider's real test-delivery tooling, not just your own logs — confirm their dashboard shows success too.
- Resist solving duplicate-delivery handling here; that's lesson 5, with its own design tradeoffs.
