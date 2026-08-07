# The Agent Loop
> Hand the model its own control flow — plan, act, observe — capped by a step budget, a termination condition, and a logged trace.

**Tier:** 6/10 - Intermediate | **Lesson handle:** `the-agent-loop`

## Intuition

Everything up through the last lesson still had you at the wheel. A tool-calling loop (Lesson 5) is your code deciding what happens next, one step at a time: you call the model, it asks for a tool, you run the tool, you call the model again with the result, and you already know roughly how many turns that takes because you wrote the sequence of decisions the task requires.

An agent is different in one specific way: you stop deciding what happens next. You hand the model a goal and a toolbox, and the model decides, turn by turn, what to do about it — which tool to call, whether the last result means it should try something else, and when it's done. Your code no longer contains the task's logic. The model's own output *is* the control flow.

That's a big transfer of power, and it's also where a huge share of "AI agent" hype and a huge share of "AI agent" horror stories both come from. The same mechanism that lets an agent debug a failing test by itself — try a fix, run the tests, read the failure, try again — is the mechanism that lets an agent loop forever burning your API budget, or confidently take five wrong actions in a row because step three's observation was ambiguous and it guessed. The engineering discipline in this lesson isn't about making the model smarter. It's about building the cage: a step budget it cannot exceed, a termination condition it must eventually satisfy, and a full trace of every plan-act-observe cycle so that when it does something strange, you have the receipts.

> **Common misconception:** "the agent loop" is a new kind of model capability. It isn't. It's an orchestration pattern in *your* code — a `while` loop that keeps calling the same tool-use API you used in Lesson 5. The model was never running a loop; you were, and you were feeding the model's own output back to itself as the deciding factor for each iteration. Nothing changed on the model side between "tool-calling loop" and "agent loop." What changed is who's driving.

## What's actually happening

Strip away the framework branding (agents, autonomous agents, ReAct, whatever your library calls it) and every agent loop reduces to the same shape, repeated:

1. **Plan** — the model looks at the goal, the conversation/trace so far, and the tools available, and decides what to do next. This is usually implicit: it's just the model's next generated turn, possibly with a "thinking" or scratchpad step where it reasons about the situation before acting.
2. **Act** — the model emits a tool call (same mechanism as Lesson 5's function-calling loop) or, if it believes the goal is met, emits a final answer instead of a tool call.
3. **Observe** — your code executes the requested tool, captures the result (success, error, output, whatever), and appends it to the context that will be sent back to the model on the next turn.

Then you go back to step 1, except now the model is planning with the added observation in hand. This pattern has a name from a well-known paper lineage — plan, act, observe, repeated in a cycle — and it is exactly the loop your code from Lesson 5 already runs. The difference in this lesson is that *the model itself decides how many cycles to run and in what order*, rather than your code hard-coding "call tool A, then tool B, then synthesize."

That distinction matters because it removes your two cheapest safety nets: you can no longer predict the number of model calls a single user request will trigger, and you can no longer predict which tools will be invoked or in what sequence. Both of those were implicitly bounded in a scripted tool-calling loop because *you* wrote the script. In an agent loop, the model writes the script, live, one step at a time — and a model can get stuck: retry the same failing action, hedge between two plans indefinitely, or declare victory prematurely on a job that isn't actually done.

So the engineering work of "building an agent" is almost entirely about the loop's *boundary conditions*, not its happy path. Three boundaries do the load-bearing work:

**Step budget.** A hard integer cap on how many plan-act-observe cycles a single agent run may execute, enforced in your code, not requested of the model. When the cap is hit, the loop stops — no exceptions, no "just one more tool call to wrap up." You return whatever partial result exists, marked as incomplete, rather than let the loop keep going. The budget is also your cost ceiling: N steps × (average tokens per step × per-token cost) is the worst-case spend for one agent run, and that's the number you tell your finance-conscious teammate, not "trust the model to be efficient."

**Termination condition.** The rule that decides the loop is *done*, as opposed to merely out of steps. The cleanest form is a structured signal: the model calls a dedicated `finish` or `submit_answer` tool with its result, rather than you trying to detect "done" by pattern-matching prose in a free-text response. A model that emits plain text instead of a tool call is ambiguous — is that a final answer, a clarifying question, or a stall? Forcing termination through a tool call (or a schema-validated final-answer field) removes that ambiguity and gives you one clean branch: tool call means keep looping, finish-call means stop and return.

**Logged trace.** Every step's plan (if you extract reasoning), the tool call requested, the arguments, the observation returned, and a timestamp — written somewhere you can replay after the fact. This is not optional debugging polish; it is the only way you will ever answer "why did the agent do that" for a run that already finished and can't be re-asked. Traces are also what Lesson 10 builds observability infrastructure on top of — this lesson is where you start emitting the events that later lesson aggregates and routes on.

```mermaid
stateDiagram-v2
    [*] --> Plan
    Plan --> Act: model chooses a tool call
    Plan --> Terminated: model calls finish/submit
    Act --> Observe: your code executes the tool
    Observe --> Plan: result appended to context
    Plan --> BudgetStop: step count == cap
    Terminated --> [*]
    BudgetStop --> [*]
```

**Every cycle exits one of three ways: the model decides it's done, your code cuts it off at the step cap, or it keeps looping — there is no fourth path where the loop just trails off.**

Two things go wrong far more often than "the model was dumb": unbounded loops and silent context growth. Unbounded loops happen when a team ships without a step cap because "the model usually finishes in 3-4 steps" — until a request hits an edge case where the model retries the same failing tool call over and over, and now the loop runs 40 times before someone notices the bill. Silent context growth happens because every observation gets appended to the running context and never pruned: by step 15, the prompt is enormous, most of it is stale tool output the model doesn't need anymore, latency has crept up on every single call, and you're paying full input-token price to re-send observations from three steps ago that no longer matter. Both are boundary-condition failures, not intelligence failures, and both are fixed the same way this lesson fixes them: with an explicit budget and explicit context management, not with a smarter prompt.

## The workflow (copy this)

This is the shape of a minimal, safe agent loop. Language-agnostic — adapt the tool-call mechanics to whatever SDK you're using (this reads naturally against Anthropic's Messages API tool-use format, but the structure applies broadly).

1. **Define the toolbox**, same as Lesson 5: each tool has a name, a JSON-schema-described input, and a handler function. Add one more tool beyond your task tools: a `finish` tool whose schema captures the final answer (and, ideally, a `status` field like `"complete"` / `"gave_up"` so a stuck agent can self-report rather than silently hit the budget).

2. **Set the step budget up front**, as a plain integer, before the loop starts. Pick it from the task's realistic complexity plus margin, not from "as high as possible" — a coding-fix agent might need 15-20 steps; a single-lookup agent might need 3. Log the budget alongside the run so you can tell later whether a run failed by running out of room or by looping pointlessly within room it had.

3. **Loop**, tracking step count:
   ```
   step = 0
   trace = []
   context = [system_prompt, user_goal]

   while step < MAX_STEPS:
       response = call_model(context, tools=toolbox + [finish_tool])
       trace.append({step, response, timestamp: now()})

       if response.is_tool_call and response.tool_name == "finish":
           return {status: "complete", result: response.tool_input, trace}

       if response.is_tool_call:
           observation = execute_tool(response.tool_name, response.tool_input)
           trace[-1].observation = observation
           context.append(response)          # the model's turn
           context.append(observation)       # the tool result, as the next turn
       else:
           # model produced plain text instead of a tool call — treat as a nudge point,
           # not a silent pass-through: either re-prompt it to use finish/a tool,
           # or treat repeated bare text as a stall signal
           context.append(response)
           context.append(force_tool_use_reminder())

       step += 1

   # budget exhausted without a finish call
   return {status: "budget_exhausted", trace}
   ```

4. **Manage context growth explicitly.** Decide, on purpose, what happens to old observations: keep them all (simplest, gets expensive and slow past ~10-15 steps), summarize older steps into a compressed note once the context crosses a size threshold, or drop full tool output after N steps and keep only a short result summary. Whichever you pick, make it a deliberate policy in the loop, not an accident of "we never removed anything."

5. **Persist the trace as you go**, not only at the end. If the process crashes at step 12 of 20, you want steps 1-11 on disk, not gone. Append each step's record to a log store (a file, a table row, a tracing backend) synchronously with the loop, not batched at the end.

6. **Guard side-effecting tools.** Any tool in the toolbox that mutates real state (sends an email, charges a card, deletes a file, calls a write API) needs its own gate — a confirmation step, a dry-run mode, or a human-in-the-loop pause — independent of the step budget. The budget stops runaway *looping*; it does nothing to stop a single well-formed but wrong tool call from doing real damage. That's Lesson 8's job (guardrails on the tool boundary), and an agent loop is exactly the context where skipping it hurts most, because the model is choosing the tool calls, not you.

7. **Return the trace with the result**, always, complete or not. A caller (a human, or your own logging pipeline) needs to see the path, not just the destination — especially for a `budget_exhausted` run, where the trace is the only way to tell whether the agent was one step from done or hopelessly stuck.

```mermaid
sequenceDiagram
    participant U as Caller
    participant L as Loop (your code)
    participant M as Model
    participant T as Tools

    U->>L: goal
    loop until finish or step cap
        L->>M: context + tool schemas
        M-->>L: tool call or finish call
        alt tool call
            L->>T: execute(tool, args)
            T-->>L: observation
            L->>L: append observation to context, log step
        else finish call
            L-->>U: result + full trace
        end
    end
    L-->>U: budget_exhausted + partial trace (if cap hit)
```

**Your code stays in the loop the whole time — it just lets the model pick the next move instead of scripting it.**

## Produce the artifact

Build a small agent loop end to end, deliberately using a toy domain so you can focus on the boundary conditions rather than the task logic. A good exercise domain: a "research assistant" agent with three tools — `search_notes(query)` (searches a small local set of text files you seed yourself), `read_note(id)`, and `finish(answer, status)`. Give it a goal like "find out what decision was made about X and why" where the answer requires reading more than one note and cross-referencing them — enough to force at least 2-3 real steps.

Required pieces, all runnable:
- The toolbox with real schemas and real handler functions (not stubs).
- A step budget (start at 6-8) enforced in code, with a test that proves it: seed a tool that always errors, run the agent, and confirm the loop halts at the cap instead of looping forever.
- A `finish` tool as the only path to a `complete` status.
- A trace log written to a file or table as the loop runs, containing every step's tool call, arguments, and observation.
- A short report (a few paragraphs) reflecting on a real trace: how many steps did a successful run take, did the model ever call a tool that clearly wasn't needed, did context length visibly grow across steps, and what would you change about the toolbox or prompt if you watched it make one obviously wasteful move.

Optional stretch: add context summarization — once the trace exceeds 4 steps, collapse everything before the most recent 2 into a single summarized "prior progress" note, and confirm downstream steps still succeed with the compressed context.

## Pitfalls

- **No step budget, or a budget that's a suggestion in the prompt instead of an enforced integer in code.** Telling the model "try to finish within 5 steps" is a request, not a control. Enforce the cap where the model cannot argue with it: in your loop's exit condition.
- **Detecting "done" by parsing prose instead of requiring a `finish` tool call.** Free-text pattern matching ("if the response contains 'the answer is'...") breaks the moment the model phrases things slightly differently, and it can't distinguish "I'm done" from "I'm stuck and giving up" from "I have a clarifying question." A dedicated finish tool with a structured schema removes the ambiguity.
- **Letting context grow unbounded across steps.** Every added observation makes every subsequent call slower and more expensive, and past a point it also makes the model worse at attending to what actually matters in the (now huge) context. Decide a context policy on purpose.
- **No trace, or a trace only written on success.** The runs you most need visibility into are the ones that failed or ran out of budget — write the trace incrementally, not as a final "if success, log it" step.
- **Treating the step budget as the only safety mechanism.** A budget bounds *how long* the agent can run; it does nothing to bound *what damage one step can do*. A single tool call inside step 2 of 20 can still send a real email or delete a real record. Side-effecting tools need their own gate regardless of where they sit in the loop — see Lesson 8.
- **Confusing "agent" with "more capable."** An agent loop doesn't make the underlying model better at the task; it just lets the model take more turns and use more tools per user request. If the model can't do the task in one well-scaffolded call, it often can't reliably do it in ten unscaffolded ones either — it can more convincingly *look* like it's making progress while doing so, which is worse, not better, because it costs more before you find out.
- **Skipping observation error-handling.** When a tool call fails (bad arguments, downstream API error, timeout), the observation you feed back needs to say so clearly, in a form the model can act on ("tool returned error: invalid note id") — not a raw stack trace, and not silence. A model that gets an ambiguous or missing observation after a failed tool call will often just repeat the same failing call.

## Terms used

- **Plan-act-observe** — the three-phase cycle underlying an agent loop: the model reasons about what to do (plan), emits a tool call (act), and your code returns the tool's result for the model to reason over next (observe).
- **Step budget** — a hard cap, enforced in code, on the number of plan-act-observe cycles a single agent run may execute before being forced to stop.
- **Termination condition** — the rule (ideally a dedicated `finish` tool call) that tells your loop the agent has reached a real conclusion, as distinct from merely running out of steps.
- **Trace** — the ordered, persisted record of every step in an agent run: model output, tool call, arguments, observation, and timestamp, kept independent of whether the run succeeded.
- **Context growth** — the accumulation of appended observations across steps, which increases token cost and latency on every subsequent call unless managed by summarization, truncation, or pruning.
- **Side-effecting tool** — a tool whose execution changes real state outside your system (sends, charges, deletes, writes) as opposed to a read-only tool (searches, reads, looks up), and therefore needs its own approval gate independent of the loop's step budget.
- **ReAct-style loop** — a common informal name for the plan-act-observe pattern, from the line of research that popularized interleaving reasoning traces with tool actions; used loosely across frameworks to mean "the model reasons, then acts, then reasons again over the result."

## Going deeper

- Compare a bounded agent loop against Lesson 5's scripted tool-calling loop on the same task: write both, and notice exactly which decisions moved from your code into the model's hands. That diff is the entire lesson in concrete form.
- Read your own trace output after a multi-step run and count how many steps were actually necessary versus how many were the model re-deriving something it already knew from two steps back — that's your context-management signal.
- Once you're comfortable with a single agent loop, look at how multi-agent orchestration (one agent's `finish` output becomes another agent's goal) composes the same step-budget-and-trace discipline at a higher level — the boundary conditions don't get easier, they just move up a layer.
- For grounding an agent's tool results in your own data rather than the model's memory, see the retrieval-integration lesson in this guide — many real agents' "search" tool is exactly that retrieval pipeline wrapped as a callable.
- For the guardrail layer that must sit around any tool an agent can call — validating inputs before execution and outputs before they drive a side effect — see this guide's guardrails-and-output-validation lesson, and the companion ai-safety-and-guardrails material for the broader safety framing.

## Check yourself

1. What specifically changes between a tool-calling loop (Lesson 5) and an agent loop? Is it a difference in the model's capability, or in something else?
2. Why is a dedicated `finish` tool call a more reliable termination signal than trying to detect "the model seems done" from its plain-text output?
3. A step budget of 20 is set, and a run hits it without finishing. What does the step budget actually protect you from, and what does it *not* protect you from?
4. Why does context length tend to grow across an agent run, and name two concrete policies for controlling it.
5. You inherit an agent loop with a step budget and a finish tool, but no trace logging. What specific failure will you be unable to diagnose the first time this agent does something wrong in production?

<details><summary>Answers</summary>

1. The model's capability is unchanged — same tool-calling mechanism as Lesson 5. What changes is *who decides the sequence of steps*: your code decided it explicitly in Lesson 5's script; here the model decides it, turn by turn, based on its own read of each observation.
2. Plain-text detection requires guessing intent from prose, which breaks under paraphrasing and can't distinguish "done," "stuck," and "asking a question." A dedicated finish tool with a structured schema is unambiguous: either the model calls it (done) or it doesn't (keep looping).
3. The budget protects you from unbounded *duration and cost* — the loop cannot run forever or bill forever. It does not protect you from a single step doing real damage (a bad side-effecting tool call), and it does not guarantee the agent's answer, if it does finish, is correct — that's a separate validation concern (Lesson 8).
4. Context grows because every observation from every step gets appended to what's sent back to the model on the next call, and by default nothing is ever removed. Two policies: summarize older steps into a compressed note past a size threshold, or truncate/drop full tool output after N steps while keeping a short result summary.
5. You won't be able to reconstruct *why* it did the wrong thing — which tool it called, what arguments it used, what observation it got back that led to the bad next step. Without a trace, a bad production run is a black box you can't debug after the fact, even though the step budget and finish tool were both working correctly.

</details>

## TL;DR

- An agent loop is the same plan-act-observe (tool-calling) mechanism as Lesson 5's loop, except the *model* decides the sequence of steps instead of your code scripting it.
- Nothing about the model changed — the engineering shift is that you lose your two cheapest safety nets: predictable call count and predictable tool sequence.
- A **step budget**, enforced as a hard integer in code, is the non-negotiable cost and runaway-loop ceiling.
- A **termination condition** should be a dedicated `finish` tool call, not prose pattern-matching — it removes ambiguity about done vs. stuck vs. asking a question.
- Log a **full trace** of every step incrementally as the loop runs, not just on success — it's the only way to debug a run after the fact.
- Manage **context growth** on purpose (summarize, truncate, or prune) — unmanaged, it silently raises latency and cost every step.
- The step budget bounds how *long* an agent can run; it does nothing to bound what damage one *single* tool call can do — side-effecting tools need their own gate (Lesson 8).
- "Agent" means more turns and more autonomy over the sequence, not a smarter model — a task the model can't do in one well-scaffolded call, it often can't reliably do in ten unscaffolded ones either.
