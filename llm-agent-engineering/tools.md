# LLM & Agent Engineering: Tools

> The staff engineer's instrument panel for LLM and agent systems: the tokenizer, the trace viewer, the eval harness, the schema validator, and the cost meter — what each one actually answers, when to reach for it, and the one blind spot that will burn you if you trust it too far.

Most people debug LLM systems by reading model output and squinting. That works until it doesn't — until the agent loops, the cost triples overnight, or retrieval quietly rots and nobody notices for a week. The difference between a mid-level and a staff-level practitioner here is not a bigger model; it is a working instrument panel. You cannot see tokens with your eyes, you cannot see cost per session in a print statement, and you cannot see why the model chose the wrong tool by staring at the final answer. Each tool below turns something invisible into something you can read off a gauge.

This guide assumes the vocabulary from [the concepts ladder](./concepts.md): tokens and context windows (Rung 1), structured output (Rung 2), embeddings and retrieval (Rung 4), the tool-calling loop (Rung 5), agent loops and memory (Rung 6), and evals (Rung 8). If any of those feel thin, read the [dictionary](./dictionary.md) first.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Tokenizer** | "How big is this really, and where does the model think the boundaries are?" | Before every context-budget decision, when pricing surprises you, when a UUID or code block behaves oddly |
| **Trace / observability viewer** | "What actually went into the model, and what came out, at every step?" | Any multi-step agent failure; any prod incident; the moment output looks wrong |
| **Eval harness** | "Did this change make things better or worse, across cases, not just the one I tested?" | Before shipping any prompt/model/retrieval change; before and after every refactor (Rung 8) |
| **Schema validator + retry loop** | "Is this output machine-usable, and if not, why did it break the contract?" | Every structured-output path (Rung 2); every tool-call argument (Rung 5) |
| **Cost & token meter** | "What is this costing per call, per session, per day — and which call is the whale?" | Before launch; during any traffic ramp; the morning after a bill spike |
| **Prompt playground / diff sandbox** | "What does this exact prompt do, in isolation, with nothing else moving?" | Isolating a prompt bug from a pipeline bug; comparing two phrasings; reproducing a report |
| **Retrieval inspector** | "What chunks did the query actually pull, and were they the right ones?" | Any RAG answer that is wrong, vague, or confidently off ([RAG](../rag/_index.md), Rung 4) |
| **LLM-judge harness** | "How good is this output at scale, when I can't hand-grade thousands?" | Online eval sampling; large offline suites where exact-match doesn't apply |

---

## Core tools, deeply

### The tokenizer

**What it is.** A tokenizer is the function that turns your text into the integer sequence the model actually consumes, and turns the model's output integers back into text. It is the ground truth for three things that everyone else guesses at: how much context you are spending, how much you are being billed, and where the model's notion of a "unit" sits inside your string.

**How a staff engineer uses it.** Not once, at the start — continuously, as a budgeting instrument. The tutorial usage is "count the tokens in a prompt." The staff usage is treating the context window as a fixed budget you allocate line-item by line-item: system prompt gets N, conversation history gets M, retrieved chunks get K, and you leave headroom for the response. When a long-running agent (Rung 6) starts overflowing context, you do not just crank up summarization blindly — you tokenize each component and find out *which* one grew. Usually it is the accumulated scratchpad or a tool that returns a giant blob. You also tokenize adversarially: paste in the kind of input a real user sends (a pasted spreadsheet, a base64 image, a stack trace) and watch a 500-word message become 4,000 tokens because it is full of rare sub-word pieces.

**One power move.** Tokenize your *few-shot examples* and your *tool definitions* separately, and price them as fixed overhead paid on every single call. Teams routinely discover that 60% of their per-call cost is a bloated system prompt and five verbose tool schemas that ride along on every request, dwarfing the actual user turn. Trim there and you cut the whole bill, not one request.

**Blind spot.** The tokenizer tells you size and boundaries; it tells you nothing about *quality*. A prompt can be perfectly budgeted and still be terrible. It also cannot tell you whether the model will *attend* to the tokens you paid for — burying the key instruction in the middle of a 100K-token context is a well-known way to have the model ignore tokens you correctly counted and paid for.

### The trace / observability viewer

**What it is.** A trace viewer records every inference call end-to-end: the fully-assembled prompt (system + history + retrieved context + user turn), the raw completion, every tool call the model emitted, every tool result you injected back, plus model version, latency, and token counts. Tools in this category include LangSmith, Langfuse, Braintrust, and OpenTelemetry-based pipelines (all named in Rung 10). For an agent, a single "run" is a *tree* of these calls, and the viewer lets you walk it.

**How a staff engineer uses it.** The single most important habit: **read the fully-rendered prompt, not your template.** Ninety percent of "the model is being dumb" turns out to be "the prompt the model received is not the prompt you think you sent" — a variable didn't interpolate, retrieval injected the wrong chunks, the history got truncated, or a tool returned an error string that is now sitting in context confusing the model. The trace shows you the *actual* bytes. For a multi-step agent, you walk the tree from the top and find the first step where reasoning diverged from reality — that is your fault line. Everything downstream is the model coping with bad input, not the root cause.

**One power move.** Trace in production with a stable correlation ID that ties the agent run to the user session and the downstream side effects. When a user says "it deleted the wrong file," you pull that one trace and read the model's stated reasoning at the exact step it chose the tool — the audit log the [approval-gate](./lessons/L07-human-approval-gate.md) work (Rung 7) told you to keep is what makes this a 30-second lookup instead of a day of archaeology.

**Blind spot.** A trace shows you *what* happened, not *why the weights produced it*. It cannot tell you the counterfactual — "would a different phrasing have worked?" For that you leave the trace and go to the playground to run the experiment. Traces also balloon in storage and can quietly capture PII from prompts; sampling and redaction are not optional at scale.

### The eval harness

**What it is.** A harness that runs a fixed dataset of inputs through your system and scores the outputs against expectations or rubrics — the machinery behind Rung 8. It is the only tool here that answers "is it *better*," as opposed to "what happened" or "how big."

**How a staff engineer uses it.** As a regression net, not a report card. The tutorial framing is "measure quality." The staff framing is: every bug you fix becomes a permanent case in the suite so it can never silently return, and every change — prompt tweak, model swap, retrieval-k change — runs the whole suite before and after. You build the dataset to include the four buckets from Rung 8 deliberately: representative normal cases, known hard cases, adversarial inputs (the prompt injections from Rung 9), and regression cases. The staff move is refusing to ship a prompt change on the strength of "I tried it and it looked better" — that is testing on one input and calling it done.

**One power move.** Wire the eval suite to run in CI on every change to a prompt file, a tool schema, or the retrieval config, and *block the merge* on a regression. This converts prompts from untracked magic strings into versioned, tested artifacts — which is the whole difference between an LLM feature that degrades under team churn and one that holds.

**Blind spot.** An eval is only as honest as its dataset. A suite of 20 cases you wrote yourself encodes *your* blind spots — it will happily pass a system that fails on the input distribution you never imagined. Evals measure the cases you thought of; production finds the ones you didn't. Treat a green suite as necessary, never sufficient, and feed real production failures back into it constantly.

### The schema validator + retry loop

**What it is.** The guardrail around structured output (Rung 2) and tool-call arguments (Rung 5): a schema (JSON Schema, a typed model, or the API's native constrained decoding) plus the logic that validates the model's output and, on failure, retries with the error fed back in.

**How a staff engineer uses it.** As a contract enforcer at every boundary where model output flows into code. The naive path trusts the model to emit valid JSON; the staff path assumes it will occasionally not, and makes that a handled, logged, bounded event rather than a 3am exception. When you validate tool arguments *before* execution (Rung 5), you get two wins: you never run a tool with garbage, and the validation error, injected back as a tool result, is often enough for the model to self-correct on the next turn. The key discipline is **bounding the retry** — a validate-fail-retry loop with no cap is a way to turn one bad response into a runaway cost incident.

**One power move.** Log every validation failure with the raw offending output. The *pattern* of failures is a design signal: if the model keeps omitting a field, your schema description for that field is unclear, or the field is genuinely ambiguous for the inputs you see. You fix the prompt, not the retry count.

**Blind spot.** A validator proves the output is *well-formed*, never that it is *correct*. Perfectly schema-valid JSON can contain a hallucinated email address or a plausible-but-wrong number. Structure is not truth. Grounding and cross-checking (Rung 9) are separate work.

### The cost & token meter

**What it is.** Per-call accounting of prompt tokens, completion tokens, model, and derived cost, aggregated up to per-session and per-day. It is the gauge that Rung 10 tells you to instrument, and the one teams most often bolt on only after the first scary invoice.

**How a staff engineer uses it.** To find the whale. Cost in LLM systems is almost never uniform — a small fraction of sessions (the long agent runs, the ones that hit the retry loop, the ones dragging a huge context) consume most of the money. You aggregate cost per session and look at the tail, not the average. The average is comfortable and lies; the p99 session is what blows the budget. You also watch cost as a *leading indicator of a bug*: a sudden climb in tokens-per-session usually means an agent is looping or the context is accumulating cruft, and the meter catches that before the trace does.

**One power move.** Alert on cost-per-session crossing a threshold, wired the same way you'd alert on latency or error rate (this is the exact Rung 10 handle). A runaway agent loop is financially identical to a memory leak; you want a pager, not a monthly surprise.

**Blind spot.** The meter tells you *how much*, never *whether it was worth it*. A cheap session that returns a wrong answer that costs a customer is far more expensive than an costly one that succeeds. Cost per call is only meaningful next to a quality signal from your evals — optimize them together or you will proudly ship a system that is cheap and bad.

### The prompt playground / diff sandbox

**What it is.** An isolated environment to run one exact prompt against a model with everything else held still — no pipeline, no retrieval, no agent loop. The scientific-method instrument: change one variable, observe.

**How a staff engineer uses it.** To answer "is this a prompt bug or a pipeline bug?" — the first fork in almost every investigation. You lift the *rendered* prompt out of a failing trace, drop it into the playground, and reproduce the bad output with nothing else moving. If it reproduces, the prompt is the problem and you iterate there. If it doesn't, the problem is upstream — retrieval, history assembly, tool results — and you just saved yourself from "fixing" a prompt that was never broken. You also use it to compare two phrasings head-to-head, and to probe temperature: run the same prompt several times to see whether a failure is deterministic or a sampling artifact (Rung 1).

**One power move.** Reproduce from the trace's exact rendered prompt, not your template. The gap between the two *is* the bug more often than the prompt wording is.

**Blind spot.** The playground is single-shot and hermetic; it cannot reproduce failures that only emerge from *accumulation* across a long agent run, or from the interaction between steps. It proves things about one call, not about a trajectory.

### The retrieval inspector

**What it is.** A view into what your retrieval layer actually returned for a query: the top-k chunks, their similarity scores, and ideally the source documents (Rung 4; full treatment in [RAG](../rag/_index.md) and [Pinecone](../pinecone/_index.md)).

**How a staff engineer uses it.** When a RAG answer is wrong, the fork is: bad *retrieval* or bad *generation*? The inspector settles it in seconds. You read the chunks that were injected. If the right information isn't among them, no prompt tweak will save you — the model never saw the answer, and you have a chunking, embedding, k, or re-ranking problem. If the right chunk *is* there and the model still answered wrong, now it's a generation/prompt problem. Skipping this step is why people spend days tuning prompts for a retrieval bug.

**One power move.** Inspect the similarity scores, not just the chunk text. A top result at a weak score means retrieval is scraping the barrel — the corpus probably doesn't contain the answer, and the honest fix is to say so rather than let the model confabulate from thin context (a direct Rung 9 hallucination trigger).

**Blind spot.** The inspector shows what was retrieved for *this* query; it cannot tell you what the *right* chunk would have been if it isn't in your index at all. Silent corpus gaps look identical to retrieval working perfectly on a corpus that simply lacks the answer.

### The LLM-judge harness

**What it is.** A second model prompted to score the first model's output against a rubric — the scale tool for evals (Rung 8) when exact-match or human grading won't scale to thousands of cases.

**How a staff engineer uses it.** Sparingly and with calibration. You use it for online eval sampling — score a slice of live traffic to catch regressions early — and for large offline suites of open-ended outputs. But you *calibrate the judge against human labels first*: score a few hundred cases both ways and measure the agreement. An uncalibrated judge is a confident number generator. You design the rubric to be concrete and binary where possible ("does the answer cite a source: yes/no") because vague rubrics ("rate quality 1–10") produce noise.

**One power move.** Force the judge to give its reasoning *before* its score (chain-of-thought, Rung 2), and log both. The reasoning is auditable; a bare score is not, and you'll want the reasoning the day the judge and a human disagree on a case that matters.

**Blind spot.** The judge carries known biases (Rung 8): toward its own style, toward longer answers, toward confident-sounding prose regardless of correctness. It will reliably reward a fluent, wrong answer over a terse, right one unless your rubric specifically defends against that. Never let an unaudited LLM judge be the last gate before a user sees output.

---

## Choosing under pressure

Four situations cover most of what you'll actually face. In each, reach for the right instrument *first* — the wrong first move costs you the most time.

**"The output is wrong and I don't know why."** Trace viewer first, always. Read the fully-rendered prompt before you touch anything. The bug is usually in what the model *received*, not in the model. Only after the trace tells you the prompt was correct do you move to the playground to interrogate the wording.

**"A RAG answer is confidently wrong."** Retrieval inspector first. Settle "did the model even see the answer?" before you spend a minute on the prompt. This one fork saves the most wasted effort in the whole domain.

**"The bill spiked overnight."** Cost meter first, sorted to the tail. Find the whale sessions, then pull *their* traces to see what they did — almost always a looping agent or an accumulating context, both visible as climbing tokens-per-session before anything else breaks.

**"I want to ship a prompt or model change."** Eval harness first, before and after, on the full suite — never on the single input that made you think the change was good. If there's no suite yet, building the 20-case suite *is* the task; the change waits.

---

## Setup that pays rent

The staff move is boring and it is everything: the incident is not the time to add logging. Every tool above is far more valuable installed *before* you need it, because the failure you're debugging already happened and you cannot retro-capture a trace you never recorded. Instrument in this order, from the start:

- **Tracing from day one, on every call.** A trace you didn't capture is evidence you'll never get back. Turn it on before your first real user, sample it down later if volume demands. Include the fully-rendered prompt, not the template — the whole value is seeing what the model actually got.
- **Correlation IDs threaded through the stack.** Tie every inference call to a session and to any side effect it caused. This is what turns "it did something wrong" into a single trace lookup, and it's nearly impossible to add cleanly after the fact. It pairs directly with the audit log the approval-gate work (Rung 7) already requires.
- **Cost and token counts logged per call, aggregated per session.** Wire the cost-per-session alert (Rung 10) before launch, not after the first invoice. A runaway agent loop is a financial incident and you want a pager for it.
- **An eval harness scaffolded before the first prompt is "done."** Even three cases beats zero. The point is to have the *rails* in place so that the day you fix a bug, capturing it as a permanent regression case is one line, not a project. Wire it into CI so prompt files become tested artifacts.
- **Schema validation with bounded retries on every structured-output boundary.** Decide the retry cap up front. An unbounded validate-retry loop is a latent cost incident waiting for its triggering input.
- **A playground path that reproduces from real traces.** Make it trivial to lift a rendered prompt out of production and re-run it in isolation. If reproduction is hard, every investigation starts uphill.

Configure these while the system is calm and you are thinking clearly. When the agent is looping in production and the bill is climbing, you will be very glad the gauges were already lit.

---

## See also

- [Debugging at Staff Level](./debug.md) — the playbook that uses every instrument above
- [Concepts ladder](./concepts.md) — the rungs these tools serve
- [Dictionary](./dictionary.md) — every term, defined
- [RAG](../rag/_index.md) — retrieval, chunking, and the failure modes the retrieval inspector surfaces
- [MCP & Agent Governance](../processes/mcp-agent-governance/_index.md) — the governance layer over tool-calling and agents
- [Hardening AI-Generated Code](../processes/hardening-ai-generated-code/_index.md) — the security layer for adversarial failure modes
