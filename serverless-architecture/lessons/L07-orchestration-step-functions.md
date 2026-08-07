# Orchestration vs Choreography
> Hand-chaining functions rots; a managed state machine holds progress, retries, and waits cheaply — orchestration centralizes control, choreography reacts to events.

**Tier:** 7/10 - Orchestration | **Lesson handle:** `orchestration-choreography`

## Intuition

Picture a kitchen. One way to run it: the head chef calls out every step in order — "sear the meat, now plate the sauce, now garnish, now pass it to the window" — and if the sauce station is slow, the chef knows it and waits. That's orchestration: one place holds the recipe and the current step.

The other way: each station watches for a signal and reacts. The grill finishes and shouts "meat's up," which triggers the sauce station, which shouts "sauce's up," which triggers garnish. Nobody holds the whole recipe. It works fine for three stations. It falls apart when you have twenty stations, some steps need to wait five minutes, some need a human to taste-test before continuing, and you need to answer "where's ticket #4021 right now?" without interrogating every station.

Serverless functions have the same problem. One function calling another function (or dropping a message that triggers another function) is choreography — cheap to start, and it rots as the workflow grows. A managed state machine that owns the sequence, the retries, and the waiting is orchestration — more setup, but it scales with complexity instead of fighting it.

## What's actually happening

In Lesson 1 you learned a function is a stateless unit of compute triggered by an event. In Lesson 2 you learned events come from HTTP, queues, schedules, and streams. Neither of those lessons said anything about what happens when a **business process** needs five or six functions to run in a specific order, with some running in parallel, some waiting on a human, and all of them needing to survive a transient failure without dropping the whole job on the floor.

That's the gap orchestration fills. Two shapes exist for wiring functions together into a multi-step process:

**Choreography** — each function does its job and then emits an event (a queue message, a stream record, an object landing in storage) that the next function is subscribed to. There is no central conductor. Every function knows only its own job and the shape of the event it produces. This is how event-driven systems are "supposed" to look in diagrams — loosely coupled, reactive, no single point of control.

**Orchestration** — a separate component, external to any one function, holds the definition of the whole workflow: step 1 then step 2, run steps 3a and 3b in parallel, wait for callback here, retry step 4 up to three times with backoff, if step 5 fails go to the cleanup step. The functions themselves stay dumb — each one just does its job and returns a result to the orchestrator. AWS's implementation of this idea is Step Functions, which models a workflow as a state machine: a JSON/YAML definition of states (Task, Choice, Wait, Parallel, Map, Succeed, Fail) and the transitions between them, executed by a managed service that persists exactly which state each execution is in.

### Why choreography rots

Choreography is genuinely the right call for a small number of loosely related reactions — "when a file lands in this bucket, resize it," "when an order is placed, send a receipt email." One trigger, one function, done. The trouble starts when a *business process* — not just a reaction — needs multiple functions to run in a meaningful sequence with shared awareness of where things stand. Three things degrade as the chain grows:

1. **Progress becomes implicit.** Nothing in the system can answer "how far along is request #4021?" without you tracing which queues have which messages and cross-referencing logs across five functions. There is no row anywhere that says "this workflow instance is on step 3."
2. **Failure handling gets duplicated.** Each function in the chain has to reimplement its own retry logic, its own dead-letter handling, its own "what do I do if the thing I called is down" logic — because there's no shared state machine backing all of them.
3. **The dependency graph lives in nobody's head but the original author's.** Function A triggers B triggers C or D depending on a flag; F is also triggered by C under some conditions. Six months later, changing the order requires reading every function's code to reconstruct the graph, because the graph was never written down anywhere — it's smeared across trigger configurations.

None of these are exotic problems. They are the same problems distributed systems always have (shared state, retries, visibility) reappearing because "just chain some Lambdas together" quietly built a distributed system without anyone deciding to.

### What a managed state machine buys you

Step-Functions-shaped orchestration takes the workflow definition out of code and puts it in a declarative graph the service itself executes and persists. Concretely, that gets you:

- **Durable progress.** The service, not your code, tracks which state an execution is in. If the whole account goes idle for six hours because a step is `Wait`-ing on a human approval, that's fine — nothing is running (and so nothing is billed) while it waits; the execution just resumes when the callback token is returned.
- **Retries and backoff as configuration, not code.** "Retry this Task state up to N times, waiting exponentially longer each time, then fall through to a Catch state" is a few lines of JSON, applied per-state, instead of hand-rolled try/catch-and-loop logic duplicated inside every function.
- **Native waiting.** A `Wait` state can pause for a fixed duration, until a timestamp, or until an external system calls back with a task token — cheaply, without a function sitting there polling and burning invocation time.
- **Fan-out and fan-in.** `Parallel` states run branches concurrently; `Map` states run a step over every item in a collection (dynamically fanning out to however many elements are in an array) and wait for all of them before continuing.
- **A visual, inspectable graph.** Because the workflow is a declared graph rather than implicit control flow spread across triggers, tooling can render it and show you exactly which state a specific execution is sitting in, which state it failed at, and what the input/output was at each step.

The tradeoff is real, not free: you're introducing another moving part (the state machine definition and the service that runs it), another thing to author and version, and another layer between "event happens" and "code runs." For a two-step reaction, that's overhead you don't want. For a workflow with five-plus steps, conditional branches, retries that matter, or a human-in-the-loop wait, it's overhead that pays for itself the first time someone asks "why did order #900 get stuck."

### Choosing between them

The decision isn't "orchestration is better" — it's about where control should live relative to how many participants care about the outcome and how much the sequence itself is the point.

- If a function's job is genuinely self-contained — react to this one event, do one thing, maybe emit one event of your own — choreography is simpler and there's no state machine to babysit. Loose coupling is a feature: producers don't need to know who's listening.
- If the *sequence itself* is business logic — this must happen before that, this step needs to retry independently of that one, someone needs to see where request #4021 currently sits, a human needs to approve before we continue — that sequencing belongs in an orchestrator, not smeared across trigger wiring.
- Real systems mix both. A payment-processing pipeline might be one Step-Functions-shaped orchestration internally (charge card → wait for fraud check → capture funds → update ledger, with retries and a human-review branch), while the *fact that payment succeeded* is broadcast as a choreographed event that a dozen unrelated downstream systems (analytics, email, loyalty points) independently react to. Orchestrate the workflow that has a defined shape and an owner; choreograph the broadcast that many independent, decoupled listeners react to.

## The workflow (copy this)

A repeatable way to decide and design when you're stitching more than one function together:

1. **Count the steps and ask what's at stake if one fails.** One or two functions reacting independently, no shared ordering requirement, and failure of one doesn't need to unwind the others → choreography is enough. Three or more steps with meaningful order, or a failure in step 3 needs to trigger cleanup in steps 1-2 → lean orchestration.
2. **Ask if anyone needs to know "where is this workflow instance right now?"** If a human (support, ops, the customer) will ever ask that question, you need durable, queryable progress — that's an orchestrator's job, not something to reconstruct from logs.
3. **Ask if any step needs to wait** — for a timer, a human approval, or a downstream system's callback — for more than a few seconds. Native `Wait` states in an orchestrator are cheap; a function polling in a loop to fake a wait burns duration and money and fights the stateless model from Lesson 4.
4. **Draw the graph before writing the workflow definition.** Sequential steps, parallel branches (`Parallel`), a per-item fan-out (`Map`), and conditional branches (`Choice`) are the primitives — sketch which shape each part of the process needs before encoding it.
5. **Attach retry and catch policies per step, not globally.** A network call to a flaky third party might retry five times with backoff; a step that validates input shouldn't retry at all — it'll fail the same way every time. Put the policy on the state it belongs to.
6. **Keep the functions themselves dumb.** Each Task state's function should do one job and return a result — it should not know it's step 3 of 7, and it should not call the next function directly. The orchestrator's definition is the only place the *order* lives.
7. **Let broadcast-style side effects stay choreographed.** Once the orchestrated workflow reaches a meaningful milestone (order confirmed, payment captured), emit an event for anyone unrelated to react to — don't fold every downstream consumer into the state machine just because you have one.

## Produce the artifact

Sketch — on paper or in a text file, doesn't need to run — a state machine definition (Step-Functions-shaped, pseudocode is fine) for a workflow you actually have or can imagine: something with at least one sequential dependency, one retry-worthy step, and one wait. Example shape to fill in with your own steps:

```
StartAt: ValidateOrder
States:
  ValidateOrder:
    Type: Task
    Next: ChargeCard
    Catch: [ States.ALL -> RejectOrder ]

  ChargeCard:
    Type: Task
    Retry: [ ErrorEquals: ["PaymentGateway.Timeout"], MaxAttempts: 3, BackoffRate: 2.0 ]
    Next: WaitForFraudReview

  WaitForFraudReview:
    Type: Wait
    SecondsPath: "$.reviewWindow"     # or a callback token instead of a timer
    Next: FraudDecision

  FraudDecision:
    Type: Choice
    Choices:
      - Variable: "$.flagged", BooleanEquals: true, Next: ManualReview
    Default: FulfillOrder

  ManualReview:
    Type: Task          # waits on a human via a task token
    Next: FraudDecision

  FulfillOrder:
    Type: Task
    Next: Succeed

  RejectOrder:
    Type: Fail
```

For each state, write one sentence: what would happen if this were choreographed instead (which functions would need to know about which other functions, and what would silently break). That contrast is the point of the exercise — it's where you'll feel the rot described above instead of just reading about it.

```mermaid
flowchart TD
    A[ValidateOrder] -->|ok| B[ChargeCard]
    A -->|invalid| R[RejectOrder]
    B -->|retry up to 3x| B
    B --> C[WaitForFraudReview]
    C --> D{Flagged?}
    D -->|yes| E[ManualReview]
    D -->|no| F[FulfillOrder]
    E --> D
    F --> S[Succeed]
```
**One state machine, one owner of progress — every arrow here is configuration, not a function calling another function.**

## Pitfalls

- **Choreographing a workflow that has a real sequence.** If step 2 genuinely cannot start before step 1 finishes and step 3 needs to know if step 1 or step 2 failed, wiring that through queue triggers means reimplementing a state machine badly, by hand, without anyone calling it that.
- **Orchestrating a simple, independent reaction.** Wrapping "resize the image that just landed in storage" in a full state machine is pure overhead — one Task state calling one function is a worse version of just triggering the function directly.
- **Polling instead of waiting.** A function that loops, checking every few seconds whether a condition is met, burns billed duration the whole time it waits (Lesson 8) and fights the stateless, short-lived model from Lesson 4. A `Wait` state, or a callback token that resumes the execution when an external system calls back, costs nothing while idle.
- **Retry policies applied uniformly.** Retrying a validation failure five times produces the identical failure five times — wasted attempts and wasted time. Retries belong on steps where the failure might be transient (a network call, a rate limit), not on steps where failure is deterministic.
- **Losing sight of who's dumb and who's smart.** If a Task-state function starts calling other functions directly "just this once, to save a round trip," the orchestration graph stops being the source of truth and you're back to choreography wearing an orchestrator's clothes.
- **Treating every event as needing a central owner.** Not every domain event needs to plug into an orchestrated workflow. If ten unrelated systems just want to know "a user signed up," a broadcast event is the right shape — forcing that into a state machine's Task states means the orchestrator now has to know about every future subscriber, which defeats the loose coupling that made the event worth broadcasting in the first place.

> **Common misconception:** "Orchestration means centralized and choreography means decentralized, so one is always more scalable than the other." Scalability of *throughput* is unrelated to this choice — both patterns run on the same underlying FaaS scaling model from Lesson 5. What orchestration centralizes is *control and visibility of a specific workflow's progress*, not compute capacity. A poorly designed state machine and a poorly designed event chain scale their invocations identically; the difference shows up in debuggability and correctness, not requests-per-second.

## Terms used

- **Orchestration** — a central component holds the definition of a multi-step process and directs each step, tracking progress explicitly.
- **Choreography** — each component reacts independently to events it's subscribed to; no component holds the whole sequence.
- **State machine** — a model of a process as a set of named states and the transitions between them; Step-Functions-shaped orchestrators execute a declared state machine rather than code you write to loop and branch yourself.
- **Task state** — a state that invokes a unit of work (typically a function) and waits for its result.
- **Wait state** — a state that pauses execution for a duration, until a timestamp, or until an external callback arrives, without consuming compute the whole time.
- **Choice state** — a state that branches to different next states based on the input.
- **Parallel state** — a state that runs multiple fixed branches concurrently and waits for all to finish.
- **Map state** — a state that runs one branch once per item in a collection, dynamically fanning out to however many items exist.
- **Callback token / task token** — a token an orchestrated workflow hands to an external system (often a human-facing one) so that system can resume the paused execution later, rather than the workflow polling for the answer.
- **Retry / Catch policy** — per-state configuration for how many times and with what backoff to retry a failure, and where to route execution if it still fails.

## Going deeper

- AWS Step Functions documentation (state machine language, state types, service integrations, and the distinction between Standard and Express workflows) — read this qualitatively for how a production orchestrator models retries, waits, and callback tokens; treat any specific limits or pricing you see there as needing a fresh check rather than something to memorize from this lesson.
- Look up "saga pattern" for how choreography and orchestration are the two classical strategies for coordinating a distributed transaction across services — the same tension shows up outside of serverless, in any microservice architecture.
- If you want to feel the rot firsthand, take a choreographed chain of three or four functions you've built (or can imagine) and try to answer "which execution is currently stuck and why" without a central tracker — that friction is the entire argument for orchestration in one exercise.

## Check yourself

1. Why does a chain of functions triggered by each other's output events tend to become harder to operate as more steps are added, even though each individual function stays simple?
2. What does a `Wait` state let you avoid doing that a plain function would otherwise have to do to "wait" for something?
3. Give an example of a workflow where choreography is the right call and orchestration would be overkill, and explain why.
4. Why does putting a retry policy on every state uniformly usually turn out to be wrong?
5. In a payment pipeline that's internally orchestrated, why might the final "payment succeeded" event still be broadcast choreography-style to other systems instead of being added as more Task states in the same state machine?

<details>
<summary>Answers</summary>

1. Because no single place tracks which step a given workflow instance is on, retry/failure logic gets duplicated across functions, and the overall sequence exists only implicitly in trigger configuration — so answering "where is this stuck" or "what runs after what" requires reconstructing the graph by reading every function instead of reading one definition.
2. It avoids a function looping and polling to fake a pause, which would burn billed duration the entire time and fight the short-lived, stateless execution model — a `Wait` state (or a callback token) costs nothing while the execution is paused.
3. Something like "resize an image when it lands in storage" — one trigger, one function, no shared sequence, no step depends on another's state. Wrapping that in a state machine adds a graph and a service to manage for a relationship that was already fully expressed by the trigger itself.
4. Because failures aren't uniformly transient — a validation failure will fail identically every time it's retried, wasting attempts and time, while a flaky network call genuinely might succeed on a later attempt. Retry policy has to match the failure mode of that specific step, not be applied blanket-wide.
5. Because the orchestrated workflow has one defined shape and one owner (the payment process itself), while "payment succeeded" is relevant to an open-ended, unrelated set of downstream consumers (analytics, email, loyalty). Folding all of them into the state machine's Task states would force the orchestrator to know about every future subscriber, defeating the loose coupling that made broadcasting the event worthwhile in the first place.

</details>

## TL;DR

Choreography — functions reacting to each other's events with no central conductor — is simple and loosely coupled, and it's the right call for independent, one-off reactions. It rots once a real multi-step business process is smeared across trigger wiring: progress becomes invisible, retry logic gets duplicated per function, and the sequence lives only in the original author's head. A Step-Functions-shaped managed state machine fixes this by moving the sequence into a declared graph that a service executes and persists — durable progress tracking, per-state retry/catch policies, cheap native waiting (including human-callback waits), and fan-out/fan-in via Parallel and Map states — while keeping individual functions dumb, self-contained Task states. Choose orchestration when the sequence itself is business logic worth tracking and inspecting; choose choreography for loosely coupled, independent reactions and for broadcasting a milestone to unrelated downstream listeners. Most real systems use both at once, at different layers.
