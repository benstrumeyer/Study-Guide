# The Network Is Not a Function Call

> **The most expensive lie in software**: a remote call looks exactly like a local function call, and that resemblance will cost you money, data, and sleep until you stop believing it.

**Tier:** Beginner  ·  **Lesson handle:** A "three outcomes" note for one real remote interaction, spelling out the lost-response middle case and what breaks if the client naively retries.

---

## Intuition

Picture two ways to sign a contract with a business partner.

In the first scenario, you meet in person. You hand the document across the desk. She reads it, signs it, and hands it back. You watch every step. If something goes wrong — she refuses, drops the pen, tears the paper — you see it happen immediately. There are two outcomes: you leave with a signed contract, or you leave knowing it was not signed. Definitive. Clean. Either/or.

In the second scenario, you mail the contract. You seal the envelope, drop it in a mailbox, and wait.

Now the space of possible outcomes explodes. The letter could arrive, she signs it, and the signed copy comes back to you: success, obvious. Or the letter gets lost in a sorting facility, she never sees it, and you receive nothing back: failure, and if you wait long enough, obvious. But there is a third outcome that the in-person model never had. The letter arrives, she signs it that same afternoon, seals the return envelope — and then a truck strikes the postal van carrying it home. The contract is signed. She believes it's done. You receive nothing and have no idea whether she ever saw it. You don't know if you should send another copy, because if she already signed once and you send again, she may wonder what is wrong with you. You don't know if you should call, because calling might reveal that the mail never arrived, or it might reveal that it arrived just fine and you're being paranoid. You are in genuine, irreducible uncertainty about the state of the world.

That third outcome — the server acted, the response was lost, you received nothing and cannot distinguish this from the server never acting at all — is the root fact of distributed systems. Every concept in this guide is downstream of it.

The network is the postal system. Your remote calls are the letters. And unlike physical mail, you cannot ask the carrier whether the package was delivered. You can only wait and decide what to do with the silence.

---

## What's Actually Happening

### The local call has two definitive outcomes

When your code calls a function in the same process — a sort, a lookup, a calculation — there are exactly two things that can happen. Either the function returns a value (including a deliberate exception or error code), or the process dies and takes both caller and callee with it. In both cases, the caller knows what happened. A return value is information. A thrown exception is information. A process crash takes the whole program down together; there is no partial survival to worry about.

This is a tremendous luxury that most programmers internalize so completely they forget it exists. The call either finishes or it doesn't; you always find out which. Even error paths are certain. "An error occurred" definitively means the operation did not complete successfully. You can reason about what to do next based on solid ground.

### The remote call adds a third outcome: silence

When your code calls a function on another machine — over HTTP, over a message queue, over a database socket — it is not calling a function. It is composing a message, serializing it into bytes, handing those bytes to the operating system's network stack, trusting them to travel through cables and switches and routers and more network stacks and arrive at a different machine, be deserialized back into a function call, execute there, produce a result, and then have that result travel the same treacherous path in reverse back to you.

At any point in that chain, something can go wrong — and the caller may never find out.

The three outcomes of a remote call are:

**Outcome 1 — Observed success.** The request arrives, the server processes it, the response arrives. You receive a confirmation. The operation happened. You know it happened.

**Outcome 2 — Observed failure.** The request cannot be sent (no route to host, connection refused), or the server returns an explicit error response, or the request arrives but the server crashes before processing it and you eventually get a connection reset. In all these cases, you have information: something went wrong, and — critically — for some of these, you can be reasonably confident the server never acted on your request.

**Outcome 3 — Silence.** The request was sent. You wait. Nothing comes back. Eventually you give up. You do not know whether the request arrived at the server. You do not know whether the server started processing it. You do not know whether it finished processing, committed the result, and then the response got dropped. From your side, all you know is: I sent something, I waited, I got nothing.

This third outcome is not an error. It is not a success. It is the absence of information, and it is fundamentally different from anything a local call can produce.

### Why silence looks identical regardless of cause

Here is what makes this so painful in practice. Silence looks the same whether:

- The request was lost before reaching the server (so the operation definitely did not happen).
- The server received the request, began processing, and then crashed (so the operation may be half-done).
- The server completed the operation in full and the response was lost on the way back (so the operation definitely did happen, and you just don't know it).

From your side, from the client's perspective, these are indistinguishable. The timeout fires, you have nothing, and you must decide what to do. There is no reliable way to tell which of these three scenarios you are in.

This is not a bug. It is not something that will be fixed in a future network protocol. It is a structural property of communication over a medium that can lose, delay, or duplicate messages. The Two Generals Problem (which you will encounter properly at Rung 5) proves mathematically that you cannot achieve guaranteed certainty over a lossy channel, no matter how many acknowledgments you add.

### The killer corollary: an observed error is not proof the operation did not happen

This is the most expensive mistake developers make when first working with distributed systems. The mental model imported from local programming is: "If I got an error, the operation failed." In local programming, that is mostly correct. In distributed systems, it is dangerously wrong.

Consider a payment charge. Your code calls the payment processor's API. The network drops the response. Your library raises a timeout exception. You log "payment failed" and send the user an error page. But what if the charge actually went through? What if the processor received the request, authorized the charge, committed it to their database, sent back "200 OK" — and only then the response got eaten by a flaky network hop between their datacenter and yours?

The user's card has been charged. You have logged "payment failed." The user, frustrated, tries again. Now they're charged twice. You have sent them an error message about a charge that succeeded.

This happens. Not in theory. In production. In large systems at scale. The cost of this mistake is real money, angry customers, and difficult reconciliation work.

The correct mental model is not "error means it didn't happen." The correct model is: "error on a remote call means I don't know what happened." Sometimes an error is early enough in the lifecycle — connection refused before sending — that you can be confident. But a timeout or a dropped response after sending tells you nothing about whether the server acted.

### The network's other rude behaviors

Once you accept that messages can be lost, several companion behaviors come along for free. They all stem from the same underlying reality: the network is a physical medium staffed by software stacks that make best-effort promises.

**Unbounded delay.** Unlike a local function call, which returns in microseconds to milliseconds, a remote call can take arbitrarily long. Not just because the server is slow — but because network queues fill up, switches drop and retransmit packets, garbage collectors pause processes for hundreds of milliseconds, and load balancers reroute mid-request. There is no upper bound on how long a message can take to arrive, short of your decision to give up.

This means there is no such thing as "the call hasn't returned yet, so the server must be slow." The call could be delayed anywhere in the chain. And there is no timeout value that definitively means "the server didn't act." A call that times out after thirty seconds might have its request sitting in a queue that will drain in thirty-one seconds. Setting the timeout to sixty seconds just moves the problem.

**Reordering.** Two messages sent in sequence from the same client may arrive out of order at the server. If you send "create account" and then "update account email," the server might receive the update before the create. This is rare on well-behaved networks but possible, particularly when messages take different paths through the network or when one is dropped and retransmitted. Systems that assume message order is preserved make subtle mistakes.

**Duplication.** Networks and infrastructure layers sometimes deliver the same message more than once. A TCP retransmit, a load balancer that replays a request after a backend restart, an at-least-once message queue delivering the same event twice — duplication happens. If your operation has side effects (charging a card, sending an email, debiting inventory), receiving the same message twice means those side effects happen twice. This is why idempotency — making operations safe to run multiple times — is not an optimization but a necessity. You'll study it deeply at Rung 4.

**Partition.** Sometimes the network does not lose a message here and there; it loses all messages between two groups of machines for a period of time. A network partition is like a wall dropping in the middle of your data center: machines on the left can talk to each other, machines on the right can talk to each other, but nobody can talk across. CAP theorem (Rung 8) is entirely about what a system must choose when this happens. For now, the important point is that partition is not exotic. Cables get cut. Cloud regions lose peering. A misconfigured firewall rule silently drops traffic. Partition happens in production systems.

### Why RPC's promise breaks precisely when you need it

Remote Procedure Call — RPC — is the programming model that makes a remote call look and feel like a local function call. You define an interface, generate client code, call a method, get a return value. The abstraction is elegant. The syntax is identical to local code.

The problem is what RPC hides. It hides the fact that the call traverses a network. It hides the fact that the network can lose the request. It hides the fact that the network can lose the response. It hides the fact that the server can partially process and then fail. The abstraction says: "Don't worry about all that. Just call the function."

And for a long time, this feels fine. In development, the network is localhost or a fast internal network. Requests complete in milliseconds. Errors are rare and usually obvious. The abstraction holds.

Then the system goes to production. Traffic increases. A server gets overloaded and starts responding slowly. The network becomes congested. A deploy goes wrong and one instance starts returning errors on every fifth request. Now the abstraction breaks, and it breaks in the worst possible way — by being invisible. The calling code has no mental model for what is happening. It was written as if the call were local. It doesn't handle the third outcome because the programming model pretended the third outcome didn't exist.

This is why RPC's resemblance to local calls is called a lie, and why the lie is expensive. It trains developers to think in two outcomes, and then surprises them with three. The more faithfully RPC mimics a local call, the more catastrophically unprepared developers are when the network shows its true nature.

The right way to use RPC — or any remote call mechanism — is to always remember that the abstraction is leaking. The call is local in syntax and remote in behavior. Every call needs a timeout. Every response needs interpretation. Every error requires asking not "did it fail?" but "do I know whether it happened?"

### The spectrum: from confident to completely uncertain

Not all remote errors are equally ambiguous. It helps to place them on a spectrum.

At the confident end: a connection refused error before the request was sent. Your TCP connection was never established. The bytes never left your machine (or left and were rejected before the server had them). Confidence level: the operation did not happen.

Slightly less confident: an explicit server-side error returned quickly. The server received the request, decided it was invalid, and returned a 400 Bad Request. Confidence level: high that the operation did not happen (though even here, a poorly written server might error after partially completing).

In the middle: a 500 Internal Server Error. The server received the request, began processing, and crashed or returned an error. You don't know how far processing got. Confidence level: low. Maybe it happened, maybe it didn't.

Near the uncertain end: a timeout without a response. You sent the request. You waited. Nothing came back. You have no idea what happened. Confidence level: none.

At the most uncertain end: you believe you received a success response, but you can't be sure the response was for your request and not a stale reply. In practice this is rare, but it illustrates that even "success" can carry uncertainty in a sufficiently complex system.

The useful habit is to ask, for every error path in your code: "What do I actually know about whether the operation happened?" And to be honest that for many error types, the answer is: very little.

---

## The Workflow (copy this)

For every remote call in your system, before writing the implementation, walk through these steps explicitly. This is not about writing more code up front — it is about answering the right questions before you're debugging a production incident at 2 AM.

**Step 1. Name the operation.**
Write down in plain English what the remote call does, from the server's perspective. Not "call the payment API" but "charge the user's card for $X and record the transaction." The more specifically you name what the server-side action is, the clearer the stakes become.

**Step 2. Enumerate the three outcomes explicitly.**
Write them down. For this specific call:
- What does success look like? What response do you receive?
- What does observed failure look like — what errors can you receive that give you reasonable confidence the operation did not happen?
- What does the middle case look like — what does silence, timeout, or ambiguous error look like, and what does it mean about whether the operation happened?

**Step 3. Decide the client's behavior in the middle case before writing code.**
This is the critical step most developers skip. The middle case is not "log and move on" by default. You must decide:
- Can you retry the operation? Is it safe to retry (is it idempotent)?
- If you retry, what do you send to let the server know this is a retry?
- If you cannot retry, how does the user find out? What do you show them?
- How do you eventually reconcile whether the operation happened?

**Step 4. Consider the effect of duplication.**
If the operation happens twice — because you retried, or because the network duplicated the request — what breaks? Charging twice is catastrophic. Creating a resource twice might be annoying but recoverable. Creating a duplicate idempotent record is fine. Know which category your operation falls into.

**Step 5. Set and justify every timeout.**
Every remote call must have a timeout. Name the timeout value and write down why it's appropriate for this operation. Too short and you'll generate spurious middle-case uncertainty. Too long and you'll tie up threads and propagate latency to callers.

---

## Produce the Artifact

Here is the three-outcomes note template. Fill this out for one real remote call in your codebase — one that matters, preferably one with a side effect like payment, email, or data mutation.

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
The tell: code that catches a timeout exception and logs "operation failed," then marks the operation as not having occurred, then allows the user to retry from scratch — without checking whether the operation already completed.
Fix: distinguish "observed failure" from "no information." A timeout goes into the middle case bucket, not the failure bucket. Either implement idempotent retries, or surface a "we're not sure what happened" state to the user, or reconcile asynchronously.

**Pitfall 2: Assuming operations are idempotent by default.**
The tell: code that retries any timed-out call on the assumption that retrying is safe.
Fix: explicitly verify whether the target operation is idempotent. Most write operations are not idempotent unless designed to be. Check the documentation, or better, design and verify idempotency yourself with a key that the server acknowledges.

**Pitfall 3: Logging "error" and moving on.**
The tell: an exception handler that logs the error and returns a failure response to the caller without distinguishing what kind of error it was or making any attempt at the middle case.
Fix: separate error handling into at minimum two branches: "we know it didn't happen" and "we don't know." These require different logging, different metrics, different user-facing messages, and different retry strategies. Treating all errors identically discards information.

**Pitfall 4: Retrying the middle case without an idempotency key.**
The tell: retry logic that resends the identical request body after a timeout. Works fine for read operations; creates duplicates for writes.
Fix: generate an idempotency key — a unique identifier for this logical operation — before making the first attempt, and include it in every retry. The server can use this key to recognize a duplicate and return the cached result without re-executing. Rung 4 covers how to build this correctly.

**Pitfall 5: Conflating "connection error" with "no side effect."**
The tell: catching a "connection refused" error and a "connection reset mid-stream" error in the same handler, treating both as "didn't happen."
Fix: connection refused before sending means confidence the server didn't act. Connection reset after sending is middle case territory. A response parsing error after receiving data is ambiguous. Know where in the request lifecycle the failure occurred; earlier failures are safer to classify as "did not happen."

**Pitfall 6: Calling the same non-idempotent endpoint on retry with no server-side dedup.**
The tell: a payment or order creation endpoint that has no concept of idempotency keys, yet the client retries on timeout.
Fix: either add idempotency key support server-side before relying on retries, or avoid retrying until you do. The short-term fix is to route the user to a reconciliation flow: "We're not sure whether your order was placed. Here's your reference number. Check your email or contact support." Ugly but honest.

---

## Terms Used

- **Remote call** — invoking code on another machine over a network. Unlike a local call, a remote call has a third possible outcome: silence, where you never learn whether the operation succeeded.

- **RPC (remote procedure call)** — a programming model that makes a remote call look and feel like a local function call. The abstraction hides loss, delay, and partial failure, which is useful for normal operation and dangerous under failure.

- **Timeout** — a bound on how long a client waits for a response before giving up. Mandatory on every network call; without it, calls hang forever and threads accumulate. A timeout that fires does not tell you whether the server acted — it only tells you that you stopped waiting.

- **Partial failure** — the defining property of distributed systems: one machine can fail while others keep running, and a call in progress may be partially complete when failure occurs. Unlike a local call, where a crash takes all parties together, a remote call can leave the server in an acted-on state while the client sees nothing.

- **Idempotency** — the property that performing an operation once or many times produces the same outcome. An idempotent operation is safe to retry on any middle-case result. Most write operations are not idempotent by default; they must be designed to be.

---

## Going Deeper

**Read:** The classic articulation of why distributed systems are different from local systems is Peter Deutsch and James Gosling's list of the Fallacies of Distributed Computing. The first fallacy — "the network is reliable" — is the parent of everything discussed in this lesson. Rung 2 works through all eight fallacies in depth.

**Practice:** Take any outbound HTTP call in a codebase you work with. Fill out the three-outcomes note for it. If the middle case handling is "log and throw," that is a finding worth surfacing. If there is no timeout, that is a higher-severity finding.

**Practice:** Find the code path that handles a payment or other financially consequential API call. Ask: if this function returns an error, does the code correctly distinguish "definitely didn't happen" from "don't know"? What is the user shown? What is logged?

**Bridge to Rung 2:** The third outcome is not the only thing local-programming intuitions get wrong about networks. It is one instance of a whole family of false assumptions that developers carry into distributed systems work. The network is not only unreliable — it has zero-latency, infinite-bandwidth, and secure assumptions baked in too. Rung 2 names all eight fallacies and maps each to a concrete class of production bugs, giving you a complete picture of where the "remote looks like local" abstraction breaks.
