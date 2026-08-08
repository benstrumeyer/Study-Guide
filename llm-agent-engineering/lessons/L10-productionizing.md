# L10 — Productionizing: Streaming UX, Cost Control, Observability

> **The operational shift**: a working LLM feature in a notebook and a reliable LLM feature in production are separated by streaming, cost accounting, full tracing, graceful degradation, and the discipline to treat the model pipeline as a software system.

**Tier:** Master · **Lesson handle:** Add structured logging to your L06–L07 agent — prompt tokens, completion tokens, model name, latency, and cost per call — and set an alert if cost per session exceeds a threshold.

---

## Intuition

The first time you wire an LLM into a product and show it to a user, two things happen: the user experiences a 3–8 second wait before they see any output, and you do not know what the call cost until you check the dashboard the next morning.

These two problems — perceived latency and invisible cost — are fixable. Streaming makes 8 seconds feel like 1.5 seconds. Instrumentation makes every call's cost visible in real time. But both require deliberate engineering that does not come "for free" from the LLM API.

Productionizing is the full stack of concerns that separate a demo from an operating system: streaming output, cost controls, observability, caching, error handling, graceful degradation, and version management. None of these are glamorous. All of them determine whether the product survives contact with real users.

---

## What's Actually Happening

### Streaming

By default, LLM APIs wait until the full completion is generated before returning it. For a 500-token response at 50 tokens/second, that is a 10-second wait with no visible progress. Users interpret this as a broken application.

Streaming sends tokens to the client as they are generated. The user sees the first characters within 200–500ms (time to first token, TTFT) and reads along as the rest arrives. The perceived speed is dramatically faster even though the total generation time is the same.

**Server-Sent Events (SSE)** is the most common streaming mechanism for web applications:

```javascript
// Server
const stream = await openai.chat.completions.create({
  model: "gpt-4o",
  messages: [...],
  stream: true
});
for await (const chunk of stream) {
  const token = chunk.choices[0]?.delta?.content;
  if (token) res.write(`data: ${JSON.stringify({token})}\n\n`);
}
res.write('data: [DONE]\n\n');

// Client
const evtSource = new EventSource('/api/stream');
evtSource.onmessage = (e) => {
  const {token} = JSON.parse(e.data);
  appendToDisplay(token);
};
```

Streaming complicates downstream processing: you cannot parse JSON from a streaming response until it is complete. For structured output tasks, stream to completion, then parse. For conversational UI, stream tokens directly to the user.

**Time to first token (TTFT)** is the latency between request and first chunk. Optimize TTFT by:
- Minimizing prompt length (fewer tokens to process before generation starts)
- Using prompt caching for repeated prefixes (reduces prefill time)
- Choosing lower-latency models or providers for latency-sensitive features

### Cost Control

LLM costs are usage-based and compound. A feature that costs $0.01 per request costs $10,000 for 1M requests. At 100M requests, that is $1M. Cost engineering is a product requirement, not an afterthought.

**Token budgeting**: Set `max_tokens` on every request. Know your typical input token count per feature. Design prompts to be as short as possible while maintaining quality.

**Model routing**: Route requests to the least-capable model that handles them correctly. Implement a router that classifies request complexity and selects the model tier:
```
Simple extraction → Haiku / GPT-4o-mini
Standard assistant → Sonnet / GPT-4o
Complex reasoning → Opus / o3
```

**Prompt caching**: For features with a large, repeated system prompt (a long tool definition, a static context), enable prompt caching. The API charges a fraction of normal input token price for the cached portion (Anthropic: 10%; OpenAI: 50%). For a 10K-token system prompt repeated on every call, this can cut per-call cost by 60–80%.

Verify hits from the response's usage fields rather than assuming caching is working — a zero `cache_read_input_tokens` across repeated calls means something upstream (a timestamp, a non-deterministic key order) is invalidating the cache:

```python
print(response.usage.cache_creation_input_tokens)  # tokens written this call (~1.25x cost)
print(response.usage.cache_read_input_tokens)       # tokens served from cache (~0.1x cost)
```

**Semantic caching**: Cache responses for semantically similar queries. If two users ask "What are your pricing plans?" in slightly different wording, return the cached response to the second query. Tools like GPTCache or custom similarity-search-over-cache implement this. Effective for high-traffic, narrow-domain assistants. Not appropriate for personalized or real-time-data responses.

**Cost budgets and alerts**: Set hard caps on spend per user, per session, and per day. Alert when approaching thresholds. Hard-stop when caps are hit (return a graceful error, not a silent failure).

```python
def check_budget(session_id: str, estimated_cost: float) -> bool:
    session_cost = get_session_cost(session_id)
    if session_cost + estimated_cost > SESSION_BUDGET:
        raise BudgetExceededError(f"Session budget ${SESSION_BUDGET} exceeded")
    return True
```

### Observability

Observability means you can answer "what happened?" for any request, without having been there when it happened. For LLM systems, the minimum observable unit is one model call:

**Per-call trace fields:**
```json
{
  "trace_id": "uuid",
  "session_id": "uuid",
  "timestamp": "ISO8601",
  "model": "claude-sonnet-4-6-20260731",
  "prompt_tokens": 1842,
  "completion_tokens": 312,
  "total_tokens": 2154,
  "latency_ms": 2341,
  "ttft_ms": 487,
  "cost_usd": 0.00823,
  "finish_reason": "stop",
  "feature": "respondent_search_assistant",
  "user_id": "u_abc",
  "cached": false
}
```

For agent systems, trace the full session:
- Parent session trace linking all model calls
- Step-level traces for each tool call
- The agent's reasoning at each step
- Human approval events (from L07)

**Alerting thresholds to set from day one:**
- P99 latency > threshold (latency regression)
- Error rate > X% (model API errors, timeout, content filter)
- Cost per session > threshold (runaway usage)
- Format failure rate > X% (structured output degradation)
- Safety classifier trigger rate spike (attack pattern)

**Observability tools**: LangSmith, Langfuse, Braintrust, and Weave are the main LLM-native options. All support traces, evals, and cost tracking. OpenTelemetry integration is available in most if you prefer a unified observability stack.

### Error Handling and Graceful Degradation

LLM APIs fail: rate limits, timeouts, content filters, capacity limits. Your system must handle these without crashing.

**Retry with exponential backoff:**
```python
import time

def call_with_retry(fn, max_retries=3, base_delay=1.0):
    for attempt in range(max_retries):
        try:
            return fn()
        except RateLimitError:
            if attempt == max_retries - 1:
                raise
            time.sleep(base_delay * (2 ** attempt))
```

**Fallback models**: If the primary model is unavailable, route to a secondary provider. If the frontier model is rate-limited, fall back to mid-tier.

**Degraded-mode responses**: When AI is unavailable, return a helpful static response rather than a 500 error. "AI assistance is temporarily unavailable. Here are the top results from keyword search."

**Content filter handling**: When the API returns a content filter block, do not expose the raw error. Return a user-friendly message. Log the input and output for review.

### Version Management

Model behavior changes with model updates. An update to "gpt-4o" can change output format, tone, or capability. Pin model versions in production.

```python
MODEL = "claude-sonnet-4-6-20260731"  # pinned version, not "claude-sonnet-4-6"
```

Upgrade model versions deliberately:
1. Run the full eval suite against the new version
2. Deploy to a small percentage of traffic (canary)
3. Compare eval scores and user satisfaction metrics between versions
4. Promote to 100% if no regressions

Treat "upgrade the model" like "upgrade a major dependency" — with a change freeze period and a rollback plan.

### Production Prompt Management

Prompts should be versioned and stored outside the codebase for features that require frequent iteration:

- Store prompts in a database or config system with version history
- Deploy prompt changes with the same rigor as code changes (eval gates, staged rollout)
- Log which prompt version was used for each request (essential for debugging)
- Use feature flags to A/B test prompt variants

### Capacity Planning

LLM API rate limits are real constraints. At scale, you may hit tokens-per-minute or requests-per-minute limits.

- Monitor rate limit headroom, not just usage
- Request limit increases proactively, not after hitting them
- Build a request queue for burst scenarios rather than dropping requests
- Distribute load across multiple API keys or providers if rate limits constrain you

---

## The Workflow

**Step 1: Implement streaming on every user-facing feature.**
If the user is waiting for the output, stream it. No exceptions. Measure TTFT.

**Step 2: Instrument every model call.**
Log the fields in the per-call trace schema above. This is infrastructure that must be in place before you hit production, not added retroactively.

**Step 3: Set up cost tracking.**
Compute cost from usage fields in the response. Aggregate by feature, user, and session. Alert on anomalies.

**Step 4: Implement retry and fallback.**
Test by intentionally triggering rate limits in staging. Verify the retry logic works and fallback kicks in when needed.

**Step 5: Pin model versions.**
Replace any alias references ("gpt-4o", "claude-sonnet") with specific dated versions in production config.

**Step 6: Build a runbook.**
Document: how to diagnose a latency spike, how to handle a cost anomaly, how to respond to a safety classifier alert, how to roll back a model version. This is operations documentation, not optional.

---

## Produce the Artifact

```markdown
## Production Readiness Checklist

**Feature:** [name]

### Streaming
- [ ] Streaming enabled for all user-facing calls
- [ ] TTFT measured and under 600ms at P50
- [ ] Client handles streaming errors gracefully

### Cost Control
- [ ] max_tokens set on all calls
- [ ] Per-session cost estimated at design time
- [ ] Budget alert configured at 2× expected session cost
- [ ] Prompt caching evaluated and enabled where applicable
- [ ] Model routing implemented for multi-tier feature

### Observability
- [ ] Per-call trace logged with all required fields
- [ ] Session-level aggregation in place
- [ ] Latency alert configured (P99 > threshold)
- [ ] Error rate alert configured
- [ ] Cost anomaly alert configured

### Reliability
- [ ] Retry with backoff implemented
- [ ] Fallback model or response defined
- [ ] Model version pinned (not alias)
- [ ] Content filter handling returns user-friendly message

### Operations
- [ ] Runbook written
- [ ] On-call rotation includes LLM cost and safety alerts
- [ ] Model upgrade process documented

### Observed metrics (first week)
- P50 TTFT: [ms]
- P99 latency: [ms]
- Error rate: [%]
- Cost per session (actual vs. estimated): [$]
- Format failure rate: [%]
```

---

## Pitfalls

**Pitfall 1: No streaming on user-facing features.**
The tell: users complain the feature "freezes" for several seconds before responding, even on fast machines. Fix: stream every user-visible response. Measure TTFT. The goal is < 600ms to first token for conversational features.

---

**Pitfall 2: No cost instrumentation until the bill arrives.**
The tell: at the end of the month, there is a $4,000 API bill, and you have no idea which feature or user drove it. Fix: instrument costs per call from day one. You cannot fix what you cannot see.

---

**Pitfall 3: Using model aliases in production.**
The tell: you deploy with `model="claude-sonnet-4-6"` and a model update changes output behavior. You spend three days debugging before realizing the model changed. Fix: always pin to a dated model version in production.

---

**Pitfall 4: No retry logic.**
The tell: any transient API error (rate limit, timeout) causes a 500 error to the user. Fix: wrap all API calls in retry-with-backoff. Log the retry count. Alert when retry rate exceeds a threshold (it signals you are approaching rate limits).

---

**Pitfall 5: No runbook.**
The tell: a cost anomaly alert fires at 2am. The on-call engineer has no documented procedure for investigating it. They escalate to the founding engineer. Fix: write the runbook before going to production. For each alert, document: what it means, how to investigate, and how to remediate.

---

**Pitfall 6: Prompt caching not evaluated.**
The tell: you have a 15K-token system prompt that is identical on every request, and you are paying full input token price for it on every call. At 100K calls/day, prompt caching would save 60–80% of that cost. Fix: audit your prompts for static prefixes. Enable caching where applicable.

---

## Terms Used

- **Streaming**: Sending model output tokens to the client as they are generated, reducing perceived latency.
- **TTFT (Time to First Token)**: The latency between sending a request and receiving the first token of the response.
- **Server-Sent Events (SSE)**: An HTTP mechanism for pushing streaming data from server to client, used for token streaming.
- **Prompt caching**: Server-side caching of key-value representations of a repeated prompt prefix, reducing cost and prefill latency.
- **Semantic caching**: Caching model responses and returning cached results for semantically similar queries.
- **Model routing**: Directing requests to different model tiers based on task complexity, to optimize cost and latency.
- **Observability**: The ability to understand system behavior from external outputs; for LLM systems, comprehensive per-call and per-session logging.
- **Per-call trace**: A structured log record for one model call, including prompt tokens, completion tokens, model version, latency, cost, and finish reason.
- **Graceful degradation**: Returning a useful partial or static response when AI is unavailable, rather than a raw error.
- **Version pinning**: Using a specific dated model version (not an alias) in production to ensure stable behavior.
- **Runbook**: Documented procedures for diagnosing and remediating specific operational alerts or incidents.

---

## Going Deeper

**Tools:** Wire up Langfuse or LangSmith now — before you need them. The instrumentation is low-effort upfront and invaluable when something goes wrong.

**Read:** Anthropic's pricing page for current prompt caching rates. OpenAI's model versioning documentation for their alias vs. pinned-version policy.

**Practice:** Take a feature you have built in this guide and run it through the production readiness checklist. Identify every unchecked item. Build a plan for addressing each before any production traffic reaches it.

**Congratulations on reaching the end of the ladder.** The 10 lessons give you the full foundational stack: how the model works (L01), how to drive it reliably (L02–03), how to extend it with knowledge (L04) and actions (L05), how to compose it into agents (L06), how to keep agents safe (L07), how to know they work (L08), how to harden them against adversaries (L09), and how to operate them at scale (L10). The field moves fast — the specific models and prices will change — but the architecture and the principles hold.
