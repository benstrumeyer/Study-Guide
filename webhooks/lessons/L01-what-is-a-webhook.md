# What Is a Webhook
> An event notification one system POSTs to another over HTTP — push instead of poll, the reverse API.

**Tier:** 1/10 - Webhooks 101 | **Lesson handle:** `what-is-a-webhook`

## Intuition

You order a package. You have two ways to find out when it arrives.

Option one: refresh the tracking page every ten minutes. Most of those checks come back "still in transit." You're burning your own time and the carrier's servers for a mostly-empty answer.

Option two: the carrier texts you the moment it's delivered. You do nothing until the thing you care about actually happens.

That second option is a webhook. It's not a special protocol, a new kind of network call, or a product you buy — it's a convention. When something happens in System A, System A makes an HTTP POST request to a URL that System B gave it in advance, carrying the details of what happened. System B's server sits there like any other web server, waiting for that POST to arrive.

Compare that to the normal way two systems talk: System B asks System A "anything new?" over and over — that's polling. A webhook flips who initiates the request. The system with the news becomes the client; the system that wants the news becomes the server. That's why webhooks get called "the reverse API" — same HTTP request/response shape you already know, just with the calling direction flipped.

This lesson is about that shape and why it exists. Nothing here is about security or reliability yet — that's every lesson after this one. Rung 1 is just: what is this thing, structurally, and when do you reach for it.

## What's actually happening

Strip away the branding and a webhook is three ordinary pieces of the web you already know:

1. **A URL you control**, sitting on a server you run, waiting to receive requests. This is called an endpoint, a listener, or a receiver.
2. **An HTTP POST request**, sent by someone else's server, arriving at that URL. The body is usually JSON, describing something that happened — "invoice.paid", "user.created", "order.shipped."
3. **A response you send back** — almost always just an HTTP status code, 200 to mean "got it," with little or no body. The sender doesn't want your data, it wants your acknowledgment.

The word "webhook" itself is just "hook" (a callback — code that runs when something happens) plus "web" (delivered over HTTP instead of, say, an in-process function call). It was coined by analogy to hooks in software: a webhook is a hook you configure across the network instead of within one process.

Here's the part that trips people up conceptually: a webhook is not a two-way conversation. System A doesn't call System B and wait for an answer to a question. System A calls System B purely to announce something, and System B's only real job in that HTTP exchange is to say "received." Any actual work System B needs to do in response happens after that exchange, not during it (you'll build that separation in Lesson 6). If you find yourself wanting the receiver to send back data System A needs right now, you don't want a webhook — you want a normal API call.

### Push vs. poll, concretely

Polling means the consumer asks repeatedly:

```
Consumer: "anything new?"  → Provider: "no"
Consumer: "anything new?"  → Provider: "no"
Consumer: "anything new?"  → Provider: "no"
Consumer: "anything new?"  → Provider: "yes, here's X"
```

Every poll after the first three was wasted work — a request made, a response computed, a connection opened, for nothing. Multiply that by every consumer polling every provider and you get load on the provider that scales with "how often do people check," not "how often does something actually happen." Polling also has a floor on freshness: if you poll every 5 minutes, you find out about events up to 5 minutes late, no matter what.

Webhooks flip this so the provider only makes a request when there's something to say:

```
Provider: (nothing happens for a while — no requests at all)
Provider: "X happened" → Consumer: "got it"
```

One request, made exactly when needed. The consumer learns about X close to the moment it happened, without ever having to ask. This is why the docs from most platforms with real-time integrations — payment processors, chat platforms, CI systems, version control hosts — offer webhooks for events and reserve polling APIs for "give me the current state of everything" queries.

### The provider's chair, the consumer's chair

The most important structural fact in this whole guide, because it decides which half of this book you're reading at any given time: **for any one webhook, exactly one side is the provider and exactly one side is the consumer, and they have almost nothing in common.**

- The **provider** is whoever's system detects the event. It owns a list of subscriber URLs, decides when to fire, builds the payload, sends the POST, and has to figure out what to do if the POST fails.
- The **consumer** is whoever registered a URL to receive it. It owns the receiving endpoint, has to prove the request is genuine, and has to do something useful with the payload without blocking the sender.

You are usually one of these roles per integration, not both. A small SaaS company consuming Stripe's webhooks is purely a consumer of Stripe's events (Lessons 2-6). If that same company later lets its own customers subscribe to its own events — "notify my Zapier account when a deal closes" — it's now also a provider (Lessons 7-10). Nothing stops one company from being a provider for its own product and a consumer of Stripe's, at the same time, in different corners of its codebase. Keep the two hats separate mentally; the failure modes and responsibilities don't overlap much.

```mermaid
sequenceDiagram
    participant P as Provider (has the news)
    participant C as Consumer (wants the news)

    Note over C,P: Setup — happens once, ahead of time
    C->>P: "Here's my URL, notify me on event X"

    Note over C,P: Later — the event actually happens
    P->>P: event X occurs
    P->>C: POST /webhook-endpoint {event data}
    C-->>P: 200 OK
    Note over C: real work happens after<br/>the response is sent
```

**The provider initiates the HTTP request; the consumer only ever responds — the opposite of a normal API call where the consumer asks and the provider answers.**

### It's still just HTTP

Nothing about a webhook requires new infrastructure. It's a normal HTTP POST, and your receiving endpoint is a normal HTTP server route — the same kind of route you'd write to handle a form submission or a client-side fetch call. If you already know how to stand up an endpoint that accepts a POST and returns a status code, you already know 80% of the mechanics. The remaining 20%, spread across the rest of this guide, is about trust (is this request really from who it claims to be), reliability (what if delivery fails or arrives twice), and process design (what happens when the volume of events outpaces how fast you can act on them).

> **Common misconception:** "A webhook is a special kind of API." It isn't an API in the sense of a set of endpoints you call to ask questions and get answers. A webhook is a single unsolicited notification. You don't send a request and wait for a response describing the current state — the provider decides, on its own timeline, to tell you something happened. If you need to ask "what's the status of order 4471 right now," that's a regular API call. If you need to be told the moment order 4471 ships, without asking, that's a webhook. Many real systems offer both: a polling/query API for "tell me the current state" and webhooks for "tell me the moment it changes."

## The workflow (copy this)

There's no code to write for this lesson — that starts in Lesson 2 — but there is a mental checklist for recognizing when webhooks are the right tool at all, versus polling or a synchronous API call.

1. **Ask: does the consumer need to react to something the moment it happens, without asking?** If yes, that's a candidate for a webhook. If the consumer just needs to look something up occasionally on its own schedule, a polling API is simpler and doesn't require the consumer to run a public server.
2. **Ask: does the provider know about the consumer ahead of time?** Webhooks require the consumer to register a URL in advance (in a dashboard, via a config API, in a settings page). If the provider has no way to know where to send events, webhooks aren't viable until that registration step exists.
3. **Ask: can the consumer run a reachable HTTP endpoint?** The consumer must have a server (or serverless function) with a public URL the provider's servers can reach. A browser tab or a mobile app on a phone generally cannot receive a webhook directly — no stable inbound address. (Real systems route around this with a backend relay or a service like a tunnel/queue in front of the end client — out of scope for this lesson.)
4. **Ask: is a single fire-and-forget notification enough, or does the caller need a real response?** Webhooks carry data one direction and expect back only an acknowledgment. If the provider needs an answer to continue — a computed value, a decision, a redirect — that's a synchronous API call, not a webhook.
5. **If all four check out, you have the right shape.** Everything after this lesson is about doing that shape safely and reliably.

## Produce the artifact

No code yet. Produce a short **decision writeup** (half a page is plenty) for one real or hypothetical integration you're familiar with, answering:

1. Name the event ("payment succeeded," "PR merged," "file uploaded"). Who detects it first — that's your provider.
2. Who needs to know, and why does polling not serve them well here (too slow, too wasteful, or both)?
3. Walk through the four questions in the workflow above for this event. Where does it hold up, where would it break down?
4. Sketch — in words, not code — what the consumer's endpoint would need to receive: what fields would matter in the payload, roughly?

This isn't busywork: it's the exercise you'll actually do before wiring up any real integration, and it forces you to identify which role (provider or consumer) you're building before you write a line of code.

## Pitfalls

- **Treating "webhook" as a synonym for "any HTTP callback."** Framework callbacks, message queue consumers, and database triggers all "react to events," but only the HTTP-POST-to-a-registered-URL pattern is a webhook. Keeping the term precise matters once you're troubleshooting — "the webhook didn't fire" means something specific and debuggable (no POST arrived at your endpoint), not a vague catch-all.
- **Expecting a two-way conversation.** New builders sometimes design their receiving endpoint to compute something and return it in the response body, assuming the provider will read and use it. It won't — most providers discard the response body entirely and only check the status code.
- **Assuming the request is trustworthy because it hit the "webhook URL."** At this rung it's tempting to think knowing the secret URL is enough security. It isn't — URLs leak into logs, browser history, and error trackers. Lesson 3 covers why signature verification is mandatory, not optional.
- **Forgetting that the provider decides the timing, not you.** You can't demand a webhook fire faster or batch differently — that's the provider's design. If your use case needs precise timing control, polling (where you set the interval) may actually serve you better than webhooks.
- **Building the receiving endpoint like a browser-facing page.** Webhook endpoints are called by machines, not humans clicking with a session cookie. They need to be reachable without a login flow (though they still need to verify the caller — just not via a browser-style session, which is what Lesson 3 covers).

## Terms used

- **Webhook** — an HTTP POST sent by a provider to a consumer's pre-registered URL, announcing that an event occurred.
- **Provider** — the system that detects the event and sends the webhook. Also called the sender or publisher.
- **Consumer** — the system that registered a URL and receives the webhook. Also called the receiver or subscriber.
- **Endpoint** — the specific URL on the consumer's server that accepts the incoming POST.
- **Payload** — the body of the POST request, typically JSON, describing the event.
- **Polling** — repeatedly asking a provider "anything new?" on a fixed interval, instead of waiting to be told.
- **Push vs. pull** — push means the data-holder initiates contact (webhooks); pull means the data-seeker initiates contact (polling, normal API calls).
- **Acknowledgment (ack)** — the response the consumer sends back, almost always just a status code, confirming receipt.
- **Callback URL** — another common name for the endpoint URL the consumer registers with the provider.

## Going deeper

- Read the webhook documentation of a platform you already use an account with (Stripe, GitHub, Slack, and similar all publish webhooks docs) — specifically the page describing available event types and the shape of a payload. You're not implementing anything yet; you're pattern-matching what you just learned against a real spec.
- Look at that same platform's "events" or "webhooks" settings page in its dashboard, if you have access to one — that registration UI is the human-facing version of "the consumer tells the provider its URL ahead of time," described abstractly above.
- Keep an eye out, over the next few lessons, for how much of "safe webhook handling" is really just "safe handling of untrusted input arriving over HTTP" — the same discipline you'd want for any public-facing endpoint, applied to a specific shape of caller.

## Check yourself

1. In your own words, what makes a webhook different from a regular API call?
2. Which side — provider or consumer — has to run a publicly reachable HTTP server, and why does that follow from the direction of the request?
3. Why is polling sometimes still the better choice, even though webhooks deliver news faster?
4. A teammate says "let's use a webhook so the browser gets notified the instant an order ships." What's wrong with that plan as stated?
5. True or false: the response body a consumer sends back after receiving a webhook usually carries data the provider needs. Why?

<details><summary>Answers</summary>

1. A regular API call is the consumer asking a question and getting an answer on demand. A webhook is the provider announcing something happened, unprompted, by making the request itself — the direction of "who calls whom" is reversed.
2. The consumer, because the provider is the one making the HTTP request; whoever receives an HTTP request has to be running a reachable server listening on some URL. The provider only needs outbound network access to reach that URL.
3. When the consumer needs to control its own check interval, doesn't want to run a public-facing server, or only occasionally cares about the current state rather than every change — polling avoids the operational burden of hosting and securing a receiving endpoint, at the cost of some freshness.
4. A browser tab has no stable, publicly reachable inbound address the provider's servers can send a POST to — it's not running a server. You'd need a backend to receive the webhook and then relay the news to the browser some other way (e.g. a websocket or a client poll against your own backend).
5. False — providers generally only check the HTTP status code of the response and discard or ignore the body. If you need the provider to receive data back from you, that's a separate, ordinary API call in the other direction, not the webhook response.

</details>

## TL;DR

- A webhook is an HTTP POST the provider (event source) sends to a URL the consumer registered in advance — push, not pull.
- It's built from ordinary parts you already know: a POST request, a listening endpoint, a status-code response.
- The provider initiates; the consumer only ever responds. There's no two-way conversation inside a single webhook exchange.
- The response is an acknowledgment (usually just a status code) — providers don't read the response body for data.
- Polling asks repeatedly and wastes requests on "nothing changed"; webhooks fire only when something actually happens.
- You're either the provider or the consumer for any given webhook, rarely both at once for the same event.
- A viable webhook needs: an event worth reacting to immediately, prior registration of the consumer's URL, and a consumer able to run a publicly reachable endpoint.
- Nothing here is safe yet — trust, replay, duplicates, and ordering are the next five lessons.
