# What Is FaaS
> A serverless function is code that runs on demand in response to an event, with no server for you to provision or keep alive.

**Tier:** 1/10 - The Function | **Lesson handle:** `what-is-faas`

## Intuition

Picture a vending machine versus a staffed snack counter. The staffed counter has a person there all shift, whether or not anyone's buying — you're paying for their presence, not just their output. The vending machine has nobody standing by. It exists as a capability, wired into place, and only "activates" the instant a coin drops and a button gets pressed. Between purchases it isn't idling, isn't costing anyone a wage, isn't even really "on" in any meaningful sense — it's just potential, waiting for a trigger.

FaaS (Function as a Service) is the vending-machine model for code. A traditional server is the staffed counter: you provision a machine (real or virtual), keep an OS and a process alive on it 24/7, and that process sits there listening, whether traffic is arriving or not. A serverless function is the vending machine: you hand the cloud provider a piece of code and a description of what should trigger it, and the provider takes care of making an execution environment exist, run your code, and disappear — over and over, as many times as needed, only when needed.

The word "serverless" is a slight misnomer and worth clearing up immediately: there are absolutely servers involved. Physical machines run your code. What's gone is *your* relationship to any particular server — you don't pick an instance size, patch an OS, keep a process alive, or know or care which physical or virtual machine handled request #4,812. The provider (AWS Lambda being the canonical example this guide anchors to) owns the entire fleet-management problem. Your job shrinks to one thing: write a function.

## What's actually happening

Strip away the marketing language and a serverless function is defined by three ingredients:

1. **Code** — a self-contained unit of logic, typically expressed as a single entry-point function (a "handler") in a supported language runtime (Node.js, Python, Java, Go, etc.).
2. **A trigger** — a declaration of *what event* should cause this code to run. That could be an HTTP request hitting an API endpoint, a message landing in a queue, a timer firing on a schedule, or a new record appearing in a stream. (The full menu of trigger types is Lesson 2's subject — for now, just know that *something* external always initiates the call. A function never runs on its own initiative.)
3. **A managed runtime environment** — the provider's infrastructure that, when the trigger fires, finds or creates a place to execute your code, runs it, captures the result, and tears the environment down or holds it briefly for reuse.

The critical shift is *inversion of responsibility*. In the traditional model, you own the server's lifecycle: you decide when it boots, you keep it patched and running, and your code is one resident of a machine that exists continuously regardless of whether it's doing anything. In FaaS, the provider owns the server's lifecycle entirely, and what you own is reduced to the function's lifecycle — which is really just "does this code correctly transform an input event into an output, every time it's called." You never issue a command to start a server. You never SSH in. You never see the underlying machine at all. If AWS decides your function's environment should run on a different physical host on its next invocation than it did on its last, that's invisible to you and irrelevant to your code, because your code was written to assume it *could* be a different host every single time.

That assumption — "assume nothing persists, assume a fresh start every time" — is the single most important mental habit FaaS demands of you, and it's why later lessons in this ladder spend so much time on statelessness (Lesson 4) and the cold-start mechanics of environment creation (Lesson 3). But at this rung, the only thing to internalize is the shape of the deal: **you supply behavior, the provider supplies existence.**

This is also why FaaS is usually described as "pay per invocation" rather than "pay per hour of server time" — a preview of Lesson 8. If nothing is triggering your function, nothing is running, and (per AWS Lambda's model) you are not billed for idle capacity the way you would be for an EC2 instance sitting there unused. The vending machine doesn't cost anything to exist quietly in a hallway; it costs something each time it dispenses a snack.

```mermaid
flowchart TD
    A[Event occurs<br/>HTTP request / queue message / timer / stream record] --> B{Provider fleet}
    B -->|No environment available| C[Provider creates a new<br/>execution environment]
    B -->|Environment already exists and idle| D[Provider reuses existing<br/>execution environment]
    C --> E[Your function code runs]
    D --> E
    E --> F[Result returned / side effect performed]
    F --> G[Environment sits idle,<br/>or provider tears it down]
    G -.->|next event, maybe much later| B
```
**One line:** every invocation starts with an event, and the provider — not you — decides whether to spin up fresh capacity or reuse what's already warm.

> **Common misconception:** "Serverless means there are no servers." False — it means *you* don't manage servers. Real machines run your code; the provider just fully owns their provisioning, patching, scaling, and teardown, and hides all of it behind the invocation interface.

## The workflow (copy this)

This is the mental checklist for recognizing and reasoning about *any* FaaS function, independent of provider or language:

1. **Name the trigger.** What real-world event causes this code to run? If you can't name one, it isn't a function yet — it's a script waiting for someone to run it manually, which is the opposite of "on demand."
2. **Write the handler as a pure-ish transform.** Given this event's data (and only this event's data — no assumption of prior calls), produce this output or perform this side effect. Treat every invocation as the function's first-ever run.
3. **Assume the environment is disposable.** Don't rely on anything written to local memory or disk surviving to the next call. (Why this matters mechanically comes in Lessons 3 and 4 — for now, just build the habit.)
4. **Let the provider handle "is there a machine ready."** You never provision capacity ahead of a spike, never decommission it after one. That's the trade you're making by choosing FaaS at all.
5. **Package and register, don't deploy-and-run.** You upload code + trigger config to the provider; you don't start a process. "Deploying" a function means telling the provider "this code exists and is wired to this trigger," not "this code is now running."

## Produce the artifact

Take any one HTTP endpoint or background task from a project you know well — even a toy one — and answer these four questions in writing. If you can answer all four crisply, you've correctly identified it as FaaS-shaped:

- **Trigger:** What single event kicks this off? (One sentence — if you need "and" to describe it, you may actually have two functions.)
- **Input:** What does the event carry — payload shape, headers, metadata?
- **Transform:** What does the handler do to that input, described without referencing any state from a previous call?
- **Output:** What does it return or what side effect does it perform, and where does that side effect land (a database, a queue, an HTTP response)?

Example, worked:
- Trigger: an HTTP POST to `/resize-image`
- Input: a JSON body with an image URL and target dimensions
- Transform: fetch the image, resize it to the given dimensions
- Output: return the resized image bytes (or a URL to where it was stored) in the HTTP response

Notice nothing in that description mentions a server, a process, uptime, or what happened on the *previous* request. That's the tell that it's a clean fit for the FaaS shape. If your example needed to reference "the connection we opened last time" or "the counter we've been incrementing in memory," flag that — it's a preview of the tension Lesson 4 tackles head-on.

## Pitfalls

- **Thinking "serverless" means literally no infrastructure exists.** It means no infrastructure *you* manage. Someone, somewhere, is still running physical machines; AWS just owns that whole layer and never surfaces it to you.
- **Treating a function like a tiny version of an always-on service.** A function is not a miniature web server that happens to scale well — it's invoked per event, and reasoning about it as "a process that's usually running" leads directly into the cold-start and statelessness traps covered in Lessons 3-4.
- **Assuming "on demand" means "instant" with zero setup cost.** The provider still has to *find or create* an environment before your code runs. That's not free, and how expensive it is (and how you influence it) is the entire subject of Lesson 3 — don't try to reason about performance yet with only this lesson's model.
- **Confusing "no server to provision" with "no capacity planning ever needed."** Concurrency limits, throttling, and reserved capacity are real levers you can pull — covered in Lesson 5 — even though you never picked an instance type.
- **Writing a "function" that's really a batch of unrelated behaviors gated by an if/else on the input.** If your one handler needs a flowchart to explain what it does depending on the event, you likely have several functions pretending to be one. Keep the trigger → transform → output story to one sentence per function.

## Terms used

- **FaaS (Function as a Service):** the cloud service category where you deploy individual functions, not servers or containers, and the provider handles execution infrastructure per invocation.
- **Handler:** the specific entry-point function in your code that the provider calls when an event arrives; the unit of code the platform actually invokes.
- **Trigger / event source:** the thing that causes an invocation — HTTP request, queue message, schedule, stream record, etc. (full taxonomy in Lesson 2).
- **Execution environment:** the sandboxed runtime instance (conceptually a lightweight, isolated compute context) the provider creates to actually run your handler for one or more invocations.
- **Invocation:** one execution of the handler in response to one triggering event.
- **Provisioning:** the traditional act of allocating and configuring a server ahead of use — the exact step FaaS removes from your responsibilities.

## Going deeper

AWS's own Lambda documentation frames this identically: Lambda is described as letting you "run code without provisioning or managing servers," where you supply a function and an event source mapping, and AWS's infrastructure handles everything needed to execute that code at the requested scale, only when there's an event to respond to. That qualitative framing — code plus trigger, infrastructure abstracted away, execution driven by events — is the core AWS Lambda documentation message this whole rung is built on, and it holds across other major providers' FaaS offerings (Azure Functions, Google Cloud Functions) even though implementation details differ.

Worth sitting with before moving to Lesson 2: FaaS didn't invent the idea of small, event-driven units of code — that's an old pattern (think Unix pipes, or message-driven actors). What FaaS adds is *making the infrastructure itself event-driven*, so that compute capacity is summoned into existence by the same event that needs it, rather than existing continuously and waiting.

## Check yourself

1. Why is "serverless" a slightly misleading name, and what does it actually mean?
2. What are the three ingredients that define a serverless function, and which one is *always* external to the code itself?
3. What's wrong with describing a function as "a small, always-running web server"?
4. In the worked "resize-image" example, what fact about the description signals it's a good FaaS fit?
5. What does "the provider supplies existence, you supply behavior" mean in practice — what specifically do you stop having to do?

<details>
<summary>Answers</summary>

1. Because real servers still run the code — what's removed is *your* responsibility to provision, patch, or keep them running. The provider owns server lifecycle; you own only function behavior.
2. Code, a trigger, and a managed runtime environment. The trigger is always external — a function never decides on its own to run; something outside it always initiates the invocation.
3. It implies the process is continuously alive and stateful between requests, which is the opposite of the FaaS model — a function is invoked fresh per event and its environment may not persist or may be reused unpredictably (subject of Lessons 3-4).
4. Nothing in its trigger/input/transform/output description references a previous call or an always-on process — each invocation is self-contained.
5. You stop choosing instance sizes, booting machines, patching OSes, and keeping a process alive continuously. You still own the correctness of the code that runs when triggered.

</details>

## TL;DR

FaaS lets you deploy just a function — code plus a declared trigger — and hands the provider (e.g., AWS Lambda) full ownership of creating, running, and tearing down the infrastructure that executes it. "Serverless" doesn't mean no servers; it means no server management on your part. Every invocation starts from an external event, and the mental model to build now — before cold starts, statelessness, and concurrency complicate it — is simply: you supply behavior, the provider supplies existence.
