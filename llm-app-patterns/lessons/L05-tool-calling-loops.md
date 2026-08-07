# Tool & Function-Calling Loops
> The model emits schema-conformant tool requests; your code executes and injects results in a bounded, error-tolerant loop.

**Tier:** 5/10 - Intermediate | **Lesson handle:** `tool-calling-loops`

## Intuition

Picture a phone call between a manager and a very capable but hands-off assistant. The manager (your code) is the only one with keys to the filing cabinet, the phone line to other departments, and the company credit card. The assistant (the model) is smart and knows *what* needs to happen, but it cannot physically do anything — it can only say "please look up order #4471" or "please charge this card $19.99." The manager hears the request, does exactly that one thing, reads the result back over the phone, and the assistant decides what to say or ask for next.

That back-and-forth — model asks, your code does, your code reports back, model asks again — is a tool-calling loop. It's the mechanism that turns a model from "a thing that writes text" into "a thing that can look things up, take actions, and change its plan based on what it finds." Nothing about the model changes between a plain chat call and a tool-calling call — the *loop* is what's new, and the loop lives entirely in your code.

The previous lesson in this ladder covered getting structured, validated output from a single call. This lesson is about what happens when a single call isn't enough — when the model needs to see the result of one action before it can decide the next one, and your code has to keep that conversation going safely.

## What's actually happening

Under the hood, a tool call is not a special API — it's a shape of response from the same completion endpoint you'd use for a plain chat message. You hand the model:

- the conversation so far,
- and a list of **tool definitions**: name, natural-language description, and a JSON Schema describing the expected input.

The model does not execute anything. It cannot reach a database, hit an API, or run code. What it can do is decide, based on the conversation and the tool descriptions, that the right next output is not prose but a **structured request to call a specific tool with specific arguments** — emitted as JSON that conforms to the schema you gave it. The response comes back with a stop reason indicating "I want to use a tool" and one or more tool-use blocks, each naming a tool and carrying its (hopefully schema-valid) input.

Your code is the only thing standing between that request and the real world. You parse the tool name and arguments, run your own function (hit the real API, query the real database, execute the real shell command), and get a result. You then send that result *back* to the model as part of the conversation, tagged so the model knows which tool call it answers. The model reads the result and decides what's next: ask a follow-up tool call, ask a different tool, or conclude it has enough information and write a final answer in plain text.

That's the loop:

1. Send conversation + tool definitions.
2. Model responds with either a final answer or one/more tool-use requests.
3. If tool-use: your code executes each requested tool, collects results.
4. Append the model's tool-use turn *and* your tool-result turn to the conversation.
5. Go to step 1.
6. Stop when the model gives a final answer, or you hit a safety limit.

The critical mental shift: the model is not "calling a function" in the programming sense. It is producing a well-formatted *request* for your code to call a function. Every safety property of the system — what's allowed to run, what needs a human to approve it first, what happens when a tool fails — is enforced by your harness code, not by the model. The model can ask for anything its tool list advertises; your code decides what actually happens.

Two details matter enough to call out before the workflow:

**Parallel tool calls.** A single model turn can request more than one tool at once (e.g., "check the weather in Paris" and "check the weather in London" in the same turn). Your loop should be able to execute all of them — concurrently if they're independent — and return *all* their results together in one turn, not split across multiple turns. Splitting them silently teaches the model that parallel requests don't work, and it stops making them.

**Errors are data, not exceptions.** If a tool call fails (bad input, downstream API down, permission denied), you don't want to crash the loop — you want to tell the model the call failed, briefly why, and let it decide whether to retry with different arguments, try a different tool, or give up and explain the failure to the user. That means: catch the error in your executor, and feed an explicit "this failed" result back into the conversation instead of raising.

```mermaid
sequenceDiagram
    participant App as Your code (harness)
    participant Model as Model
    participant Tool as Real tool/API

    App->>Model: conversation + tool definitions
    Model-->>App: tool-use request (name, args)
    App->>App: validate args against schema
    App->>Tool: execute
    Tool-->>App: result or error
    App->>Model: tool result appended to conversation
    Model-->>App: another tool-use request OR final answer
    Note over App,Model: loop repeats, bounded by a step cap
```
**One caption for the whole shape: the model only ever proposes; your code is the sole thing that executes, and every execution — success or failure — gets reported back before the model speaks again.**

## The workflow (copy this)

1. **Design the tool surface before writing loop code.** For each capability you're exposing, ask: does it need to be a dedicated, narrowly-typed tool (so you can gate, log, or render it specially), or is it fine as one option inside a broader "run this command" tool? Reversible, read-only actions (search, lookup) can usually run automatically. Actions with side effects (send, delete, charge, deploy) are candidates for a human-approval gate before execution — decide this now, not after you've shipped.
2. **Write tight tool descriptions and schemas.** The model only knows a tool through its name, description, and parameter schema — there's no other channel. State not just *what* the tool does but *when* to call it ("call this when the user asks about current order status," not just "looks up an order"). Mark required fields as required; give enums for constrained choices. A vague schema produces malformed or hallucinated arguments more often than a precise one.
3. **Build the executor with a name → function map.** One function per tool, each taking already-validated arguments and returning a result or a structured error. This is ordinary code — the model never sees it.
4. **Validate tool inputs on the way in, every time.** Even with schema-conformant output, "conformant" is not "safe" — a `path` argument that validates as a string can still be `../../etc/passwd`. Validate against your actual constraints (allowed ranges, allowed paths, allowed recipients) before executing, not just against the JSON Schema shape.
5. **Write the loop with a hard step cap and a clear termination condition.** Termination is "model returned a final answer with no more tool requests." The cap is a fixed maximum number of iterations (or a token/time budget) that unconditionally breaks the loop and returns whatever you have, even if the model wants to keep going. Never ship an unbounded `while True`.
6. **On each iteration, execute every requested tool call, in parallel where safe, and return every result together.** Don't respond to only the first tool call in a multi-call turn and drop the rest — that silently breaks the model's plan.
7. **Turn exceptions into structured tool-error results before they reach the model.** Wrap each tool execution in error handling that catches failures and produces a tagged "this call failed, here's why" result instead of raising an unhandled exception that kills the loop.
8. **Log every request and every result.** You will need this for debugging (why did it call that tool with those arguments?), for cost tracking, and for the observability lesson later in this ladder. At minimum: tool name, arguments, result summary, timestamp, iteration number.
9. **Decide your gating policy and enforce it in the executor, not in the prompt.** "Please ask before deleting anything" in the system prompt is a suggestion, not a control. If an action needs approval, the executor should pause and require an explicit approve/deny signal before running it — never rely on the model choosing to ask.

## Produce the artifact

Sketch — don't fully implement unless you're also coding this up — the tool surface and loop skeleton for a concrete scenario: **a support-ticket triage agent** that can (a) look up a customer's account by email, (b) search the knowledge base, and (c) escalate a ticket to a human queue.

Produce, in your own notes:

1. **Three tool definitions** (name, one-line description with a trigger condition, and a rough parameter list) — write them tight enough that you could hand them to someone else and they'd know exactly when each fires.
2. **A one-line gating decision per tool** — does it run automatically, or does it require approval first? Justify each in one sentence (reversibility, cost, blast radius).
3. **A loop skeleton** in pseudocode showing: the step cap, the per-iteration execute-all-requested-tools behavior, and where a tool error gets caught and converted into a result instead of propagating.

This forces the three decisions that matter most in this lesson — tool surface design, the gate/no-gate call, and bounded-loop shape — without requiring a working SDK integration.

## Pitfalls

- **Unbounded loops.** No step cap means a model stuck in a call-fail-retry cycle (or one that just keeps "double-checking") can run indefinitely, burning tokens and money with no one watching. Always cap iterations.
- **Trusting schema-conformant input as safe input.** Schema validation confirms *shape* ("this is a string"), not *safety* ("this string is a path we're allowed to write to"). Validate business rules separately.
- **Dropping parallel tool calls.** If a turn requests three tools and you only handle one, you've silently broken the model's plan and it has to re-derive what happened. Handle the full set every time.
- **Prompt-only guardrails on side-effecting tools.** "Only call `send_email` after confirming with the user" in the system prompt is advisory. If the tool can send an email and nothing in your code checks for prior confirmation, an aggressively-prompted or adversarially-steered conversation can still trigger it. Put the gate in the code.
- **Swallowing tool errors silently.** If a tool call throws and your loop just retries blindly (or crashes), you lose the chance for the model to *adapt* — e.g., try a different argument, use a different tool, or tell the user honestly that something failed. Report the failure into the conversation.
- **Growing the conversation forever.** Each loop iteration appends more content (the tool request, the tool result) to the conversation you resend every turn. On a long-running agentic task this grows without bound and eventually blows your context budget or your latency. (You'll meet the fixes — context editing, compaction — properly in later lessons on the agent loop and cost budgets; for now, just know that a tool loop that runs many iterations needs *some* plan for this, even if it's just "cap iterations low enough that it doesn't matter yet.")
- **Treating "tool use" and "agent" as the same thing.** A tool-calling loop, as covered here, is *your* code driving a fixed script: ask, execute, report, repeat, until done or capped. The next lesson's agent loop hands more control to the model itself — planning, deciding what to explore next, and reasoning about its own progress. Tool calling is the mechanism; the agent loop is one way of using it.

> **Common misconception:** "The model calls the tool." It doesn't — it can't reach your database, your filesystem, or the network. The model only ever emits a *request* to call a tool, shaped as structured data. Your code is the thing that actually executes anything, which is exactly why gating, validation, and logging all belong in your code, not in the prompt.

## Terms used

- **Tool definition** — the name, description, and JSON Schema you give the model describing a callable capability.
- **Tool-use block / tool call** — the model's structured request to invoke a specific tool with specific arguments.
- **Tool result** — the value (or error) your code sends back after executing a requested tool call, tagged to the originating request.
- **Parallel tool calls** — multiple tool-use requests emitted in a single model turn, meant to be executed together and answered together.
- **Tool choice** — a setting controlling whether the model may freely decide to use tools, must use one, must use a specific one, or is barred from using any.
- **Gating / permission policy** — a rule your executor enforces about whether a requested tool call runs automatically or needs explicit approval first.
- **Step cap / iteration limit** — a hard maximum number of loop iterations (or equivalent budget) that forces the loop to stop regardless of what the model wants.
- **Strict / schema-conformant tool input** — a mode where the platform guarantees the model's tool arguments validate exactly against your declared schema (still not a guarantee they're *safe*, only that they're *shaped correctly*).

## Going deeper

- The step from "bounded tool loop" to "the model drives its own multi-step plan" is the next lesson in this ladder — the agent loop.
- Grounding tool results in your app's real data (rather than the model's own knowledge) overlaps heavily with retrieval integration, covered earlier in this ladder — a "search the knowledge base" tool is often just retrieval wrapped as a callable tool.
- Validating and repairing tool *inputs* uses the same techniques as validating model *outputs* generally — see the structured-extraction lesson for the schema-then-validate pattern, and the guardrails lesson later in this ladder for gating side-effecting actions more rigorously.
- Providers differ in mechanics (how you register tools, how parallel calls are represented, whether there's a managed "tool runner" helper that handles the loop for you) but the conceptual loop — propose, execute, report, repeat, capped — is universal across tool-calling APIs.

## Check yourself

**Q1. Why can't the model just call your database directly instead of going through a tool-result round trip?**

<details><summary>Answer</summary>
The model has no execution environment — it only produces text/structured output. It cannot make network calls, run code, or touch a database. A tool call is a *request* shaped as data; only your harness code has the actual ability to execute anything, which is precisely what lets you validate, gate, and log every action.
</details>

**Q2. A model turn requests three tool calls at once. Your code only executes the first and returns just that result. What breaks, and why?**

<details><summary>Answer</summary>
The model planned around all three calls resolving together (parallel tool use is meant to be answered as a set). Answering only one silently contradicts the model's plan — it has to guess what happened to the other two, and over time it learns that parallel requests don't reliably get fulfilled, so it stops making them. Execute and return the full set every time.
</details>

**Q3. Why is "ask the user before deleting anything" in the system prompt not sufficient as a safety control?**

<details><summary>Answer</summary>
A system prompt instruction is advisory — the model usually follows it, but nothing enforces it. If the delete tool is callable and nothing in your executor checks for a prior confirmation signal, a sufficiently steered or adversarial conversation can still trigger the deletion. Enforce gating in code: require an explicit approve/deny before executing side-effecting tools.
</details>

**Q4. What's the difference between validating a tool call's arguments against its JSON Schema and validating them against your business rules? Give an example where the first passes but the second should fail.**

<details><summary>Answer</summary>
Schema validation only confirms shape/type (e.g., "this is a string," "this is one of these enum values"). Business-rule validation confirms the value is actually safe/allowed in context. Example: a `file_path` argument typed as `string` passes schema validation for `"../../etc/passwd"` — it's a valid string — but it should fail your own check that the path stays within an allowed directory.
</details>

**Q5. Why does an unbounded tool-calling loop pose both a cost risk and a correctness risk?**

<details><summary>Answer</summary>
Cost: every iteration is a paid model call plus whatever the tool execution costs, and a model stuck retrying or "double-checking" can run indefinitely, burning money with no natural stop. Correctness: without a cap you have no guaranteed point at which your code regains control to check progress or hand back a partial answer — a stuck loop just keeps going rather than surfacing a bounded failure you can handle.
</details>

## TL;DR

- A tool call is not the model executing anything — it's the model emitting a structured *request* your code must parse and execute.
- The loop: send conversation + tool defs → model responds with tool-use or final answer → your code executes and appends results → repeat, capped.
- Handle every tool call in a multi-call turn together — don't answer just one and drop the rest.
- Schema-conformant input is not the same as safe input — validate business rules separately from JSON Schema shape.
- Put gating for side-effecting tools (delete, send, charge, deploy) in the executor code, never rely on prompt instructions alone.
- Turn tool execution failures into structured "this call failed" results fed back to the model — don't crash the loop or retry blindly.
- Always cap the number of loop iterations; never ship an unbounded loop.
- Log every request/result pair — you'll need it for debugging, cost tracking, and observability.
- Tool calling is the mechanism; the agent loop (next lesson) is one way of using that mechanism to let the model drive its own multi-step plan.
