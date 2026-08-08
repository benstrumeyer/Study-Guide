# L06 — Agent Design: Planning, Memory & Loops

> **The reliability problem**: each step of an agent has a failure rate, and errors compound. Designing agents that fail gracefully and terminate predictably is harder than getting them to work once.

**Tier:** Intermediate · **Lesson handle:** Build a 3-step research agent (search → read → summarize); instrument every reasoning step and tool call with structured logs.

---

## Intuition

A single-turn LLM call is a function: fixed input, one output, done. An agent is a loop: the model decides what to do next, does it, observes the result, and decides again. The loop continues until the model decides it is finished, or until something stops it.

This makes agents qualitatively different from single-turn calls. A single-turn call fails in one of a small number of ways: bad output, wrong format, hallucinated fact. An agent can fail in all of those ways, on any step, with the failure potentially propagating through subsequent steps. A reasoning error at step 2 can corrupt every decision that follows.

The power is also real. A well-designed agent can break a complex task into parts, gather information from multiple sources, maintain a running understanding of the task state, and produce an output that no single model call could produce. The challenge is engineering the reliability to match the ambition.

---

## What's Actually Happening

### The ReAct Pattern

The dominant agent architecture for tool-using agents is ReAct (Reason + Act), introduced by Yao et al. (2022). The model alternates between:

- **Thought**: A chain-of-thought reasoning step where the model thinks about the current state and what to do next
- **Action**: A tool call (or a decision to stop)
- **Observation**: The tool result, injected into context for the next reasoning step

A ReAct trace looks like:

```
Thought: I need to find respondents in the US who are aged 25-34 and interested in gaming.
Action: search_respondents({"age_min": 25, "age_max": 34, "country": "US", "interests": ["gaming"]})
Observation: [{"id": "r_001", "name": "..."}, ...] (47 results)

Thought: I have 47 results. The user asked for the top 5 by engagement score. I need to sort these.
Action: rank_respondents({"ids": ["r_001", ...], "criterion": "engagement_score", "limit": 5})
Observation: [{"id": "r_042", "score": 9.2}, ...]

Thought: I now have the top 5 respondents. I can present these.
Action: FINISH
```

The thoughts are not decoration — they are the model's working memory for this task, visible in context for each subsequent step. Making reasoning explicit in the trace makes agents more reliable (the model can refer back to prior reasoning) and more debuggable (you can see exactly where it went wrong).

```mermaid
stateDiagram-v2
    [*] --> Thought
    Thought --> Action
    Action --> Observation
    Observation --> Thought: more work needed
    Observation --> [*]: FINISH
```

*The agent is in exactly one of these states at a time, looping until it emits FINISH or hits the iteration limit.*

### Planning vs. Execution

Some tasks are complex enough that planning first and executing second is better than interleaving them. A planning agent produces a task decomposition before starting execution:

```
Goal: Analyze last quarter's survey responses and produce an executive summary.

Plan:
1. Retrieve the survey schema and question list
2. Pull response counts and completion rates by question
3. For each open-text question, retrieve the top-50 responses
4. Synthesize themes from open-text responses
5. Produce structured summary: metrics + themes + recommendations
```

Separating planning from execution has two benefits: the plan can be reviewed and modified by a human before execution (see L07 on approval gates), and it keeps the execution phase focused on well-defined steps rather than open-ended reasoning.

### Memory: Three Layers

**In-context memory**: Everything in the current context window. The full conversation history, tool results, reasoning traces, system instructions. This is the agent's working memory for the current task. It is ephemeral — it does not persist across API calls in a new session. It is the most powerful form of memory (the model can directly reference any part of it) and the most expensive (every token costs).

**External memory**: A database, vector store, or file system the agent can read and write. Persistent across sessions. Accessed via tool calls. This is where agents store and retrieve long-term knowledge, user preferences, task state that must survive context resets, and any artifact produced during a long-running task.

**Summarized memory**: When a long conversation or task exceeds the context window, the agent (or your code) summarizes the history so far and replaces the full history with the summary. This is lossy but often necessary. Plan for this in long-running agents: design summaries that preserve the key state the agent needs to continue.

### Context Window Pressure in Agents

Each step of a ReAct agent adds tokens to the context (the thought, the action, the observation). Long tasks drive toward the context limit. Tool results can be large. After enough steps, you hit the context limit and the call fails.

Strategies:
- **Truncate tool results**: Never inject more than ~2K tokens per tool result.
- **Compress observations**: After K steps, summarize earlier observations before they dominate context.
- **Checkpoint to external memory**: After completing a subtask, write the result to external memory and clear the detailed trace from context.
- **Multi-agent decomposition**: Break the task into subtasks handled by different agent invocations, each with a fresh context.

The Claude API has a server-side version of "compress observations": context editing clears stale tool results out of the transcript without you having to summarize them yourself.

```python
response = client.beta.messages.create(
    model="claude-opus-5", max_tokens=4096,
    betas=["context-management-2025-06-27"],
    context_management={"edits": [{"type": "clear_tool_uses_20250919"}]},
    tools=tools, messages=messages,
)
```

### Multi-Agent Systems

For complex, long-horizon tasks, a single agent with a single context window is not enough. Multi-agent systems decompose work across specialized agents:

- **Orchestrator**: Receives the top-level task, decomposes it into subtasks, dispatches to specialist agents, assembles the final result.
- **Specialist agents**: Handle specific subtasks (retrieval, code execution, fact-checking, writing). Operate with narrower scope and fewer tools.

Multi-agent systems also enable parallelism: independent subtasks can run concurrently across multiple agent instances, dramatically reducing wall-clock time for complex tasks.

See [MCP & Agent Governance](../../processes/mcp-agent-governance/_index.md) for governance patterns across multi-agent systems.

### Termination

An agent needs to know when it is done. Options:
- The model emits a special FINISH action or produces a final-answer response (most common).
- An external condition triggers termination (a timer, a human approval, a result that meets a quality threshold).
- A hard iteration limit is reached.

Always implement a hard iteration limit. Agents can loop indefinitely if the model is confused, the task is poorly specified, or a tool keeps returning results that seem to require another step. Without a limit, you will receive a very large API bill.

### Reliability Engineering

A 10-step agent where each step succeeds 90% of the time succeeds end-to-end only 35% of the time (0.9^10). Per-step reliability matters disproportionately.

Strategies to improve per-step reliability:
- **Narrow the scope**: Simpler agents with fewer tools and a more focused task fail less.
- **Validate at each step**: Check that each tool result is reasonable before continuing.
- **Retry on recoverable errors**: Tool failures are often transient; retry with exponential backoff.
- **Break into checkpointed subtasks**: Subtask results are committed before moving on; failures restart only the failed subtask.
- **Self-critique**: After producing a draft result, have the model (or a second model) critique it before finalizing.

---

## The Workflow

**Step 1: Define the goal and the stopping condition.**
What does success look like? What artifact or answer should the agent produce? How will the agent know when it is done?

**Step 2: Enumerate the tools the agent needs.**
List every tool the agent will need to complete the task. No more, no fewer. More tools increase the chance of misuse; missing tools block completion.

**Step 3: Write the system prompt.**
Describe the goal, the available tools, the output format, and the termination condition. Include reasoning instructions: "Think step by step before each action."

**Step 4: Implement the agent loop.**
```python
MAX_STEPS = 10
messages = [{"role": "system", "content": system_prompt}]
messages.append({"role": "user", "content": task})

for step in range(MAX_STEPS):
    response = llm(messages=messages, tools=tools)
    
    if response.finish_reason == "stop":  # final text response
        return response.content
    
    if response.finish_reason == "tool_calls":
        for tc in response.tool_calls:
            result = execute_tool(tc.name, tc.arguments)  # validate + run
            messages.append(tool_result_message(tc.id, result))
            log_step(step, tc.name, tc.arguments, result)  # instrument
    
    messages.append(response)

return "Max steps reached without completion"
```

**Step 5: Instrument every step.**
Log: step number, tool name, arguments, result, and the model's reasoning (thought) for each iteration. This is not optional — without logs, debugging agent failures is nearly impossible.

**Step 6: Test on adversarial inputs.**
Tests that exercise normal paths are not enough. Test: what happens when a tool returns empty results? When a required resource does not exist? When the task is ambiguous?

---

## Produce the Artifact

```markdown
## Agent Build Log

**Goal:** [What the agent is trying to accomplish]
**Stopping condition:** [How the agent knows it's done]
**Tools:** [List]
**Max steps:** [Number]

### Test run trace
**Task:** [Input task]

Step 1:
- Thought: [Model's reasoning]
- Action: [Tool call]
- Observation: [Tool result]

[...]

Step N:
- Final response: [Agent's output]

**Steps taken:** N
**Outcome:** [Success / Failure / Hit max steps]

### Adversarial test
**Input designed to fail:** [Description]
**What happened:** [Did it loop? Gracefully fail? Crash?]
**Fix applied:** [What you changed]
```

---

## Pitfalls

**Pitfall 1: No iteration limit.**
The tell: a test task causes the agent to loop 40 times before you kill it. Your API bill includes $3.20 for that one run. Fix: always set MAX_STEPS. 10–15 is usually sufficient; if your task genuinely needs more, the design is probably wrong.

---

**Pitfall 2: Tool results too large for context.**
The tell: the agent retrieves 200 rows from a database, injects the full JSON, and by step 3 the context is 90% tool results and 10% reasoning. The model loses track of the original goal. Fix: truncate results to the decision-relevant subset. Design tools to return summaries or paginated results.

---

**Pitfall 3: Under-specifying the termination condition.**
The tell: the agent produces a result, but instead of finishing, it decides to "double-check" it and keeps going. Fix: be explicit about the stopping condition in the system prompt. "Once you have the final answer, respond with it directly and do not call any more tools."

---

**Pitfall 4: No instrumentation.**
The tell: the agent fails on 20% of tasks but you cannot tell why because you only see the final output. Fix: log every step. This is essential infrastructure, not a nice-to-have.

---

**Pitfall 5: Giving the agent more tools than it needs.**
The tell: the agent has 15 tools and occasionally calls the wrong one. Fix: scope tools to the minimum necessary for the task. If different subtasks need different tools, use different agents.

---

## Terms Used

- **ReAct**: A prompting pattern alternating Thought (reasoning), Action (tool call), and Observation (result) steps.
- **Orchestrator**: An agent that decomposes a task and dispatches subtasks to specialist agents.
- **In-context memory**: The full content of the current context window — the agent's ephemeral working memory.
- **External memory**: A persistent store (database, vector store) accessed via tool calls, surviving context resets.
- **Summarized memory**: A compressed representation of earlier conversation history, used to manage context window pressure.
- **Iteration limit**: A hard cap on the number of agent steps before forceful termination.
- **Termination condition**: The condition that signals the agent is done and should produce a final response.
- **Checkpoint**: Committing subtask results to external memory before proceeding, so failures can restart from the last checkpoint.

---

## Going Deeper

**Read:** "ReAct: Synergizing Reasoning and Acting in Language Models" (Yao et al., 2022) — the original paper; short and concrete.

**Read:** [MCP & Agent Governance](../../processes/mcp-agent-governance/_index.md) for the governance layer on multi-agent systems.

**Practice:** Add a self-critique step to your agent: after it produces a draft answer, prompt it to evaluate the answer against the original goal. Measure whether quality improves.

**Bridge to L07 — Human-Approval Gates:**
Once your agent can act autonomously, the question becomes: which actions should it be allowed to take without asking? The answer is almost never "all of them." L07 covers the human-approval gate pattern, minimal permission scoping, and how to calibrate the interruption rate so agents are useful without being dangerous.
