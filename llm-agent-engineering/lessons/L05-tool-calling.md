# L05 — Tool Calling / Function Calling

> **The mechanism of agency**: the model does not execute code — it emits a structured request; your code executes it and feeds the result back. That boundary is where safety lives.

**Tier:** Intermediate · **Lesson handle:** Build a tool-calling assistant with three tools (read file, search a list, write a result); handle invalid arguments gracefully.

---

## Intuition

An LLM without tools is a text transformer: text in, text out. It can reason, paraphrase, extract, and generate — but it cannot look up today's stock price, query your database, send an email, or check whether a user exists. Tools are how you give the model access to live state and the ability to take actions.

The name "function calling" or "tool calling" is slightly misleading. The model does not call a function. It emits a structured blob of text that says "I would like to call this function with these arguments." Your code intercepts that, calls the actual function, and feeds the result back as a message. The model has no execution environment. It has text.

This distinction matters enormously for safety. The model can suggest any action it wants; your code decides whether to allow it. Every security check, permission boundary, and audit log lives in your code, not in the model.

---

## What's Actually Happening

### The Tool Definition

Tools are defined as JSON schemas provided to the model in the API call. A typical definition:

```json
{
  "name": "search_respondents",
  "description": "Search the respondent database by demographic criteria. Returns a list of matching respondent IDs.",
  "parameters": {
    "type": "object",
    "properties": {
      "age_min": {"type": "integer", "description": "Minimum age (inclusive)"},
      "age_max": {"type": "integer", "description": "Maximum age (inclusive)"},
      "country": {"type": "string", "description": "ISO 3166-1 alpha-2 country code"},
      "interests": {
        "type": "array",
        "items": {"type": "string"},
        "description": "List of interest tags to filter by"
      }
    },
    "required": []
  }
}
```

The `description` field is the most important part. The model reads it to decide when to use the tool. A vague description produces unreliable tool selection. A precise description — including what the tool returns and when it should not be used — is the primary control surface for tool behavior.

### The Tool-Call Loop

The full interaction cycle:

```
1. API call with messages + tools defined
   → Model decides: respond in text, OR call a tool

2. If tool call:
   Response: {
     "role": "assistant",
     "tool_calls": [{
       "id": "call_abc123",
       "type": "function",
       "function": {
         "name": "search_respondents",
         "arguments": "{\"age_min\": 25, \"country\": \"US\"}"
       }
     }]
   }

3. Your code: parse name + arguments, execute the function
   → result = search_respondents(age_min=25, country="US")
   → [{"id": "r_001", ...}, {"id": "r_002", ...}]

4. Append the tool result as a message:
   {
     "role": "tool",
     "tool_call_id": "call_abc123",
     "content": "[{\"id\": \"r_001\"}, {\"id\": \"r_002\"}]"
   }

5. Send all messages back to the model for the next turn
   → Model continues reasoning or calls another tool

6. Model eventually emits a final text response — done
```

The key: each tool call is one round-trip to the API. Multiple tool calls in a single task means multiple API calls. Factor this into latency budgets.

```mermaid
sequenceDiagram
    participant App as Your Code
    participant Model as LLM
    participant Tool as Tool Function

    App->>Model: messages + tool definitions
    Model-->>App: tool_use request (name, arguments)
    App->>App: validate arguments
    App->>Tool: execute(arguments)
    Tool-->>App: result
    App->>Model: tool_result message
    Model-->>App: final text response
```

*Every tool call is a full round trip through your code — the model has no execution environment of its own.*

On the Claude API, the loop looks like this — note the model's own content (including the `tool_use` block) is echoed back verbatim before the result:

```python
response = client.messages.create(model="claude-opus-5", max_tokens=1024, tools=tools, messages=messages)
for block in response.content:
    if block.type == "tool_use":
        result = search_respondents(block.input)  # validate first, in practice
        messages.append({"role": "assistant", "content": response.content})
        messages.append({"role": "user", "content": [
            {"type": "tool_result", "tool_use_id": block.id, "content": result},
        ]})
```

### Parallel Tool Calls

Many APIs support parallel tool calls: the model can emit multiple tool-call requests in a single response when the calls are independent. Your code executes them concurrently and returns all results together. This dramatically reduces latency for tasks that need information from multiple independent sources.

```json
"tool_calls": [
  {"id": "c1", "function": {"name": "get_weather", "arguments": "{\"city\": \"NYC\"}"}},
  {"id": "c2", "function": {"name": "get_traffic", "arguments": "{\"route\": \"I-95\"}"}}
]
```

Execute both concurrently, return both results, and the model synthesizes them in one follow-up call.

### Argument Validation

The model's tool call arguments are JSON strings that it generates autoregressively. It can hallucinate argument names, use wrong types, omit required fields, or pass values that are semantically invalid (a country code that does not exist, an ID that does not exist in your database).

Always validate arguments before executing:

```python
def search_respondents(args: dict) -> str:
    # Parse and validate
    try:
        params = SearchParams(**args)  # Pydantic model
    except ValidationError as e:
        return f"Invalid arguments: {e}"  # Return error to model
    
    # Execute only if valid
    results = db.search(params)
    return json.dumps(results)
```

Return errors as string messages back to the model — it can recover, adjust its arguments, and retry. Do not raise exceptions that crash the application.

### Tool Result Size

Tool results are injected back into the context as messages. Large results (a database query returning 10,000 rows) will overflow the context window. Always truncate, paginate, or summarize tool results before returning them. A rule of thumb: keep tool results under 2,000 tokens unless the task specifically requires more.

### Tool Design Principles

**One tool, one concern.** A tool that does five things will be used incorrectly. A tool that does one thing precisely will be used correctly.

**Description-driven design.** Write the description before the implementation. If you cannot describe in two sentences when to use the tool and what it returns, the design is unclear.

**Fail informatively.** When a tool fails, return a string explaining what went wrong and what the model can try instead. "No respondents matched these criteria — try broadening the age range or removing the country filter" is a recoverable error. A Python exception traceback is not.

**Side effects are explicit.** Read-only tools (search, lookup) and write tools (send, update, delete) should be clearly labeled in their descriptions. This lets you apply different approval policies to each category.

---

## The Workflow

**Step 1: Define the tool schema.**
Write the name, description, and parameter schema. Be explicit about what the tool returns.

**Step 2: Implement the function.**
The underlying function. Validate inputs. Handle errors. Return a string (not a Python object — the model gets text).

**Step 3: Register tools in the API call.**
Pass the tool definitions array in the API request.

**Step 4: Check the response for tool calls.**
In your response handler, check if `response.tool_calls` is non-empty before processing the text content.

**Step 5: Execute and inject results.**
For each tool call, execute the function, format the result, append as a `tool` role message.

**Step 6: Loop until final response.**
Send the updated messages array back to the model. Repeat until the model emits a text response with no tool calls.

**Step 7: Add a loop limit.**
Always add a maximum iteration count (e.g., 10 tool calls per task). Infinite loops are possible if the model gets confused. Abort gracefully.

---

## Produce the Artifact

```markdown
## Tool-Calling Implementation

**Tools defined:**

### Tool 1: read_file
- Description: [your description]
- Parameters: [schema]
- Returns: [what it returns]

### Tool 2: search_list
- Description: [your description]
- Parameters: [schema]
- Returns: [what it returns]

### Tool 3: write_result
- Description: [your description]
- Parameters: [schema]
- Returns: [what it returns]

**Test scenarios:**
| Scenario | Tools called (in order) | Final answer correct? | Notes |
|----------|------------------------|----------------------|-------|
| ... | ... | ... | |

**Error handling test:**
| Invalid input | Error returned to model | Model recovery behavior |
|--------------|------------------------|-----------------------|
| ... | ... | ... |
```

---

## Pitfalls

**Pitfall 1: Trusting tool arguments without validation.**
The tell: the model passes a user ID that does not exist; your code runs the database query without validation; a downstream error surfaces with a cryptic message. Fix: validate all tool arguments with a schema (Pydantic, Zod) before executing. Return validation errors to the model.

---

**Pitfall 2: Tool results too large for context.**
The tell: a search tool returns 200 results as JSON; you inject the full JSON into context; the context overflows; the API call fails or the model loses track of the conversation. Fix: truncate or paginate results. Return only what is needed for the next decision.

---

**Pitfall 3: No loop limit.**
The tell: the model gets into a tool-calling loop (repeatedly calling the same tool with slightly different arguments, never reaching a conclusion). Your server costs pile up; the user waits forever. Fix: set a hard limit on tool-calling iterations per task. After N iterations, abort and return an error.

---

**Pitfall 4: Side-effecting tools without safeguards.**
The tell: you give the model a `send_email` tool and test it in a dev environment with real email addresses. It sends emails during testing. Fix: use test stubs for side-effecting tools in development. In production, add approval gates (L07) for any tool that sends, writes, deletes, or pays.

---

**Pitfall 5: Vague tool descriptions.**
The tell: the model calls the wrong tool for a task, or calls a tool repeatedly when it should call a different one. Fix: rewrite the tool description to be explicit about when to use it, what it returns, and what it is NOT for.

---

## Terms Used

- **Tool call**: A structured request the model emits, specifying a function name and arguments, for your code to execute.
- **Tool definition**: A JSON schema describing a tool's name, description, and parameter structure.
- **Tool result**: The string returned by your code after executing a tool call, injected back into the conversation as a `tool`-role message.
- **Parallel tool calls**: The model emitting multiple tool-call requests in one response for concurrent execution.
- **Argument validation**: Checking that the model's tool call arguments are well-formed and semantically valid before executing.
- **Side effect**: A tool action that changes state in the world (write, send, delete, pay), as opposed to read-only operations (search, lookup).
- **Loop limit**: A maximum number of tool-calling iterations per task, preventing infinite loops.

---

## Going Deeper

**Read:** Anthropic's tool use documentation and OpenAI's function calling reference — the schemas differ slightly between providers; know both if you are building multi-provider.

**Practice:** Add error recovery to your tool-calling loop: when a tool returns an error string, observe whether the model tries a different approach or gives up. Prompt it to reason about errors explicitly.

**Read:** [MCP & Agent Governance](../../processes/mcp-agent-governance/_index.md) — the governance layer for tool use in multi-agent systems.

**Bridge to L06 — Agent Design:**
Tool calling gives the model the ability to act. Agent design is the pattern for giving the model the ability to plan and execute multi-step sequences of actions toward a goal. L06 covers the ReAct loop, memory management, and reliability engineering for agents.
