# The Network Is Not a Function Call

> **The most expensive lie in software**: a remote call looks exactly like a local function call, and that resemblance will cost you money, data, and sleep until you stop believing it.

**Tier:** Beginner  ·  **Lesson handle:** A "three outcomes" note for one real remote interaction, spelling out the lost-response middle case and what breaks if the client naively retries.

---

## Intuition

Picture two ways to sign a contract with a business partner.

In the first scenario, you meet in person. You hand the document across the desk. She reads it, signs it, and hands it back. You watch every step. If something goes wrong — she refuses, drops the pen, tears the paper — you see it immediately. There are two outcomes: you leave with a signed contract, or you leave knowing it was not signed. Definitive. Either/or.

In the second scenario, you mail the contract and wait.

Now the space of outcomes explodes. The letter could arrive, get signed, and come back: success, obvious. Or it gets lost in a sorting facility and nothing comes back: failure, and if you wait long enough, obvious. But there is a third outcome the in-person model never had. The letter arrives, she signs it that same afternoon, seals the return envelope — and a truck strikes the postal van carrying it home. The contract is signed. She believes it's done. You receive nothing and have no idea whether she ever saw it. Send another copy, and if she already signed once she may wonder what is wrong with you. Call her, and you might reveal you're being paranoid. You are in genuine, irreducible uncertainty about the state of the world.

That third outcome — the server acted, the response was lost, and you cannot distinguish this from the server never acting at all — is the root fact of distributed systems. Every concept in this guide is downstream of it.

The network is the postal system. Your remote calls are the letters. And unlike physical mail, you cannot ask the carrier whether the package was delivered. You can only wait and decide what to do with the silence.

---

## What's Actually Happening

### The local call has two definitive outcomes

When your code calls a function in the same process, exactly two things can happen. Either the function returns a value (including a deliberate exception or error code), or the process dies and takes caller and callee together. In both cases the caller knows what happened. A return value is information. A thrown exception is information. A crash leaves no partial survival to worry about.

This is a luxury most programmers internalize so completely they forget it exists. Even error paths are certain: "an error occurred" definitively means the operation did not complete. You can reason about what to do next on solid ground.

### The remote call adds a third outcome: silence

When your code calls a function on another machine — over HTTP, a message queue, a database socket — it is not calling a function. It is composing a message, serializing it into bytes, handing them to the OS network stack, trusting them to travel through cables and switches and routers to another machine, be deserialized, execute there, and have the result travel the same treacherous path in reverse.

At any point in that chain something can go wrong — and the caller may never find out.

The three outcomes of a remote call:

**Outcome 1 — Observed success.** The request arrives, the server processes it, the response arrives. You know it happened.

**Outcome 2 — Observed failure.** The request cannot be sent (no route to host, connection refused), or the server returns an explicit error, or it crashes before processing and you get a connection reset. You have information — and for some of these, you can be reasonably confident the server never acted.

**Outcome 3 — Silence.** The request was sent. You wait. Nothing comes back. Eventually you give up. You do not know whether the request arrived, whether processing started, or whether it finished and committed and only the response was dropped. All you know is: I sent something, I waited, I got nothing.

This third outcome is not an error and not a success. It is the absence of information — fundamentally different from anything a local call can produce.

```mermaid
sequenceDiagram
    participant C as Client
    participant N as Network
    participant S as Server
    C->>N: request
    N->>S: request delivered
    S->>S: process & commit (side effect happens!)
    S->>N: response
    N--xC: response LOST
    Note over C: timeout fires — client sees<br/>the same silence as if the<br/>request never arrived
```

**The lost-response case: the server acted, but the client's timeout is indistinguishable from total failure.**

### Why silence looks identical regardless of cause

Silence looks the same whether:

- The request was lost before reaching the server (the operation definitely did not happen).
- The server received it, began processing, and crashed (the operation may be half-done).
- The server completed the operation and the response was lost on the way back (the operation definitely did happen, and you just don't know it).

From the client's perspective these are indistinguishable. The timeout fires, you have nothing, and you must decide what to do.

This is not a bug and will not be fixed by a future protocol. It is a structural property of communication over a medium that can lose, delay, or duplicate messages. The Two Generals Problem (Rung 5) proves you cannot achieve guaranteed certainty over a lossy channel, no matter how many acknowledgments you add.

### The killer corollary: an observed error is not proof the operation did not happen

> **Common misconception:** "If I got an error, the operation failed." In local programming that is mostly correct. In distributed systems it is dangerously wrong — an error on a remote call means *I don't know what happened*, unless the error occurred early enough that the request never reached the server.

Consider a payment charge. Your code calls the payment processor's API. The network drops the response. Your library raises a timeout exception. You log "payment failed" and send the user an error page. But what if the processor received the request, authorized the charge, committed it, sent back "200 OK" — and only then the response got eaten by a flaky network hop?

The user's card has been charged. You have logged "payment failed." The user, frustrated, tries again. Now they're charged twice, and you've shown them an error about a charge that succeeded.

This happens in production, at scale. The cost is real money, angry customers, and painful reconciliation work.

Sometimes an error is early enough in the lifecycle — connection refused before sending — that you can be confident. But a timeout or a dropped response after sending tells you nothing about whether the server acted.

### The network's other rude behaviors

Once you accept that messages can be lost, several companion behaviors come along for free, all stemming from the same reality: the network is a physical medium making best-effort promises.

**Unbounded delay.** A remote call can take arbitrarily long — network queues fill, packets get retransmitted, garbage collectors pause processes, load balancers reroute mid-request. There is no upper bound short of your decision to give up, and no timeout value that definitively means "the server didn't act." A call that times out after thirty seconds might have its request sitting in a queue that drains in thirty-one. Raising the timeout just moves the problem.

**Reordering.** Two messages sent in sequence may arrive out of order — rare on well-behaved networks, but possible when messages take different paths or one is dropped and retransmitted. If you send "create account" then "update account email," the server might see the update first. Systems that assume ordering make subtle mistakes.

**Duplication.** Networks and infrastructure sometimes deliver the same message more than once — a TCP retransmit, a load balancer replaying a request, an at-least-once queue delivering twice. If your operation has side effects (charging a card, sending an email, debiting inventory), duplication means those side effects happen twice. This is why idempotency — making operations safe to run multiple times — is a necessity, not an optimization. You'll study it at Rung 4.

**Partition.** Sometimes the network loses *all* messages between two groups of machines for a period of time — a wall dropping in the middle of your data center. CAP theorem (Rung 8) is entirely about what a system must choose when this happens. Partition is not exotic: cables get cut, cloud regions lose peering, a misconfigured firewall silently drops traffic.

### Why RPC's promise breaks precisely when you need it

Remote Procedure Call — RPC — is the programming model that makes a remote call look and feel like a local function call. Define an interface, generate client code, call a method, get a return value. Elegant abstraction, identical syntax to local code.

The problem is what it hides: that the call traverses a network, that the network can lose the request or the response, that the server can partially process and fail. The abstraction says: "Just call the function."

For a long time this feels fine. In development, the network is localhost, requests complete in milliseconds, errors are rare and obvious. Then the system goes to production. Traffic increases, a server gets overloaded, the network congests, a bad deploy makes one instance error on every fifth request. Now the abstraction breaks — invisibly. The calling code was written as if the call were local. It doesn't handle the third outcome because the programming model pretended the third outcome didn't exist.

This is why RPC's resemblance to local calls is called a lie, and why the lie is expensive: it trains developers to think in two outcomes, then surprises them with three. The more faithfully RPC mimics a local call, the more catastrophically unprepared developers are when the network shows its true nature.

The right way to use RPC — or any remote call mechanism — is to remember the abstraction is leaking. The call is local in syntax and remote in behavior. Every call needs a timeout. Every error requires asking not "did it fail?" but "do I know whether it happened?"

### The spectrum: from confident to completely uncertain

Not all remote errors are equally ambiguous. Place them on a spectrum:

- **Connection refused before sending.** The bytes never reached the server. Confidence: the operation did not happen.
- **Explicit fast server-side rejection (e.g. 400 Bad Request).** Confidence: high that it did not happen (though a poorly written server might error after partially completing).
- **500 Internal Server Error.** The server began processing and errored or crashed partway. Confidence: low. Maybe it happened, maybe not.
- **Timeout without a response.** Confidence: none.
- **A "success" you can't be sure was for your request** (a stale reply in a sufficiently complex system). Rare, but it illustrates that even success can carry uncertainty.

```mermaid
flowchart TD
    E[Remote call errored] --> Q{Where in the lifecycle<br/>did it fail?}
    Q -->|Connection refused,<br/>before request sent| A[Operation did NOT happen<br/>safe to retry as new attempt]
    Q -->|Fast explicit rejection<br/>400 / 422| B[Almost certainly did not happen<br/>fix the request, don't blind-retry]
    Q -->|500 mid-processing| C[Unknown — middle case]
    Q -->|Timeout / connection reset<br/>after request sent| C
    C --> D{Is the operation idempotent<br/>or keyed?}
    D -->|Yes| R[Retry with same idempotency key]
    D -->|No| X[Do NOT blind-retry:<br/>reconcile, or surface<br/>'we're not sure' to the user]
```

**Classify every error by where in the request lifecycle it occurred — only pre-send failures let you safely conclude "it didn't happen."**

The useful habit: for every error path in your code, ask "what do I actually know about whether the operation happened?" — and be honest that for many error types, the answer is: very little.

---

## The Workflow (copy this)

For every remote call in your system, walk through these steps before writing the implementation. This is about answering the right questions before you're debugging a production incident at 2 AM.

**Step 1. Name the operation.**
Write down in plain English what the remote call does, from the server's perspective. Not "call the payment API" but "charge the user's card for $X and record the transaction." The more specifically you name the server-side action, the clearer the stakes.

**Step 2. Enumerate the three outcomes explicitly.**
For this specific call:
- What does success look like? What response do you receive?
- What does observed failure look like — which errors give you reasonable confidence the operation did not happen?
- What does the middle case look like — silence, timeout, ambiguous error — and what does it mean about whether the operation happened?

**Step 3. Decide the client's behavior in the middle case before writing code.**
This is the critical step most developers skip. The middle case is not "log and move on" by default. Decide:
- Can you retry? Is it safe to retry (is it idempotent)?
- If you retry, what do you send so the server knows it's a retry?
- If you cannot retry, how does the user find out? What do you show them?
- How do you eventually reconcile whether the operation happened?

**Step 4. Consider the effect of duplication.**
If the operation happens twice — because you retried, or the network duplicated the request — what breaks? Charging twice is catastrophic. Creating a resource twice might be annoying but recoverable. A duplicate idempotent record is fine. Know which category yours falls into.

**Step 5. Set and justify every timeout.**
Every remote call must have one. Name the value and write down why it fits this operation. Too short and you generate spurious middle-case uncertainty; too long and you tie up threads and propagate latency to callers.

---

## Produce the Artifact

Here is the three-outcomes note template. Fill it out for one real remote call in your codebase — one that matters, preferably with a side effect like payment, email, or data mutation.

```
THREE-OUTCOMES NOTE
===================
System: [name of the system you're calling]
Operation: [plain English description of what the server-side action is]
Endpoint / call: [the specific API method or endpoint]

OUTCOME 1 — OBSERVED SUCCESS
Response that confirms it: [what you receive]
What you know for certain: [the operation happened]
Client action: [what you do]

OUTCOME 2 — OBSERVED FAILURE (confident the operation did NOT happen)
Error conditions that belong here: [list specific errors, e.g. connection refused, 404, 422]
Why you're confident the operation didn't happen: [explain]
Client action: [what you do — retry? surface error? both?]

OUTCOME 3 — THE MIDDLE CASE (silence / ambiguous / timeout)
What this looks like: [timeout after N seconds, 500 error, dropped connection after sending]
What you do NOT know: whether the operation happened
The specific risk if it DID happen and you retry: [e.g., double charge, duplicate email]
The specific risk if it did NOT happen and you don't retry: [e.g., user never created, order lost]
Client action: [your chosen behavior — idempotency key + retry? queue for reconciliation? hold and ask user?]

TIMEOUT VALUE: [N seconds/ms]
Justification: [why this value]

IDEMPOTENT?: [yes / no / with key]
If yes: how? [key sent in header? request body? deduplicated by server how?]
If no: what prevents double-execution?
```

Fill this out before writing the calling code, not after. You are not writing documentation — you are thinking through the problem. The act of filling in Outcome 3 is the work.

---

## Pitfalls

**Pitfall 1: Treating a timeout as proof of failure.**
The tell: code that catches a timeout exception, logs "operation failed," marks the operation as not having occurred, and lets the user retry from scratch — without checking whether it already completed.
Fix: a timeout goes into the middle-case bucket, not the failure bucket. Either implement idempotent retries, or surface a "we're not sure what happened" state, or reconcile asynchronously.

**Pitfall 2: Assuming operations are idempotent by default.**
The tell: code that retries any timed-out call on the assumption that retrying is safe.
Fix: explicitly verify idempotency. Most write operations are not idempotent unless designed to be. Check the documentation — or better, design and verify idempotency yourself with a key the server acknowledges.

**Pitfall 3: Logging "error" and moving on.**
The tell: an exception handler that logs the error and returns a failure response without distinguishing what kind of error it was.
Fix: separate error handling into at minimum two branches: "we know it didn't happen" and "we don't know." These need different logging, metrics, user-facing messages, and retry strategies. Treating all errors identically discards information.

**Pitfall 4: Retrying the middle case without an idempotency key.**
The tell: retry logic that resends the identical request body after a timeout. Fine for reads; creates duplicates for writes.
Fix: generate an idempotency key — a unique identifier for this logical operation — before the first attempt, and include it in every retry. The server uses it to recognize a duplicate and return the cached result without re-executing. Rung 4 covers building this correctly.

**Pitfall 5: Conflating "connection error" with "no side effect."**
The tell: catching "connection refused" and "connection reset mid-stream" in the same handler, treating both as "didn't happen."
Fix: connection refused before sending means the server didn't act. Connection reset after sending is middle-case territory. Know where in the request lifecycle the failure occurred; earlier failures are safer to classify as "did not happen."

**Pitfall 6: Calling the same non-idempotent endpoint on retry with no server-side dedup.**
The tell: a payment or order-creation endpoint with no concept of idempotency keys, yet the client retries on timeout.
Fix: add idempotency key support server-side before relying on retries, or don't retry until you do. The short-term fix is a reconciliation flow: "We're not sure whether your order was placed. Here's your reference number. Check your email or contact support." Ugly but honest.

---

## Terms Used

- **Remote call** — invoking code on another machine over a network. Unlike a local call, a remote call has a third possible outcome: silence, where you never learn whether the operation succeeded.

- **RPC (remote procedure call)** — a programming model that makes a remote call look and feel like a local function call. The abstraction hides loss, delay, and partial failure, which is useful for normal operation and dangerous under failure.

- **Timeout** — a bound on how long a client waits for a response before giving up. Mandatory on every network call; without it, calls hang forever and threads accumulate. A timeout that fires does not tell you whether the server acted — only that you stopped waiting.

- **Partial failure** — the defining property of distributed systems: one machine can fail while others keep running, and a call in progress may be partially complete when failure occurs. Unlike a local crash, which takes all parties together, a remote call can leave the server in an acted-on state while the client sees nothing.

- **Idempotency** — the property that performing an operation once or many times produces the same outcome. An idempotent operation is safe to retry on any middle-case result. Most write operations are not idempotent by default; they must be designed to be.

---

## Going Deeper

**Read:** The classic articulation of why distributed systems differ from local systems is the Fallacies of Distributed Computing, attributed to Peter Deutsch (with the eighth fallacy commonly credited to James Gosling). The first fallacy — "the network is reliable" — is the parent of everything in this lesson. Rung 2 works through all eight in depth.

**Practice:** Take any outbound HTTP call in a codebase you work with. Fill out the three-outcomes note for it. If the middle-case handling is "log and throw," that is a finding worth surfacing. If there is no timeout, that is a higher-severity finding.

**Practice:** Find the code path that handles a payment or other financially consequential API call. Ask: if this function returns an error, does the code distinguish "definitely didn't happen" from "don't know"? What is the user shown? What is logged?

**Bridge to Rung 2:** The third outcome is one instance of a whole family of false assumptions developers carry into distributed systems. The network is not only unreliable — zero-latency, infinite-bandwidth, and secure assumptions are baked in too. Rung 2 names all eight fallacies and maps each to a concrete class of production bugs, giving you a complete picture of where the "remote looks like local" abstraction breaks.

---

## Check yourself

1. What are the three possible outcomes of a remote call, and which one has no local-call equivalent?
2. Why does a timeout tell you nothing about whether the server acted? Name the three indistinguishable scenarios behind the same silence.
3. Your payment API call raised a timeout exception. Why is logging "payment failed" and letting the user retry dangerous, and what two mechanisms make retrying safe or honest?
4. Which errors let you confidently conclude "the operation did not happen," and what property do they share?
5. Beyond message loss, name three other rude behaviors of real networks and one bug each can cause.

<details><summary>Answers</summary>

1. Observed success, observed failure, and silence (timeout / no response). Silence is the one with no local equivalent — a local call always resolves to a return, an exception, or a whole-process crash.
2. The same silence results from: the request being lost before arrival (didn't happen), the server crashing mid-processing (maybe half-done), or the server completing the operation and the response being lost (definitely happened). The client cannot distinguish them; the Two Generals Problem proves no protocol can eliminate this uncertainty over a lossy channel.
3. The charge may have succeeded and only the response was lost — the retry double-charges the user. Safe/honest options: retry with an idempotency key the server deduplicates on, or route to a reconciliation flow that admits "we're not sure what happened."
4. Errors that occur before the request reaches the server — e.g. connection refused before sending, or a fast explicit rejection like 400/422. They share the property of failing early in the request lifecycle, before any server-side side effect could occur.
5. Unbounded delay (a "dead" call completes after you gave up), reordering (an update arrives before the create it depends on), duplication (the same side effect executes twice, e.g. double email or double debit), and partition (two halves of the system can't talk at all — the subject of CAP).

</details>

---

## TL;DR

- A local call has two outcomes (return or crash-together); a remote call has three: success, observed failure, and **silence**.
- Silence is the absence of information — the request lost, the server crashed mid-work, or the operation completed and the response was lost all look identical to the client.
- The Two Generals Problem proves this uncertainty cannot be engineered away over a lossy channel.
- An error on a remote call does not mean the operation didn't happen — only pre-send failures (e.g. connection refused) justify that confidence.
- The classic disaster: log "payment failed" on a timeout, user retries, card charged twice.
- Networks also delay without bound, reorder, duplicate, and partition — retries plus duplication is why idempotency is a necessity, not an optimization.
- RPC is dangerous precisely because it hides all this behind local-call syntax; the abstraction breaks invisibly under production load.
- Every remote call needs a timeout, and every timeout needs a justification.
- For every remote call, write the three-outcomes note *before* the code — deciding middle-case behavior (keyed retry, reconciliation, or honest "we're not sure") is the real work.
