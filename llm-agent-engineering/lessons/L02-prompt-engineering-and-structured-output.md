# L02 — Prompt Engineering & Structured Output

> **The core skill**: a prompt is not a question — it is a full specification of instruction, context, and format that shifts the model's output distribution toward exactly what you need.

**Tier:** Beginner · **Lesson handle:** Write a prompt that extracts structured JSON (name, email, company) from free-text business cards; make it work on 10 varied inputs without a single validation failure.

---

## Intuition

Think about how you would train a new analyst. You would not just say "summarize this document" and hope they divine the format you want. You would say: here is the document, here is the output format I need, here is an example of a good summary, here are the constraints (three bullets, under 50 words each, no jargon). The more explicit the specification, the less they have to guess — and the less variance you get across analysts, across days, across moods.

Prompting is the same discipline applied to an LLM, except the model has learned from a much larger and more diverse set of examples than your analyst, which makes it responsive to a wider range of specifications — but also means it comes with a lot of prior behavior that your instructions need to override or steer.

The key insight: you are not describing a task to a human and trusting their judgment to fill the gaps. You are constructing a token sequence that, given the model's learned distributions, makes your desired output the most probable continuation. That framing tells you what matters: exactness of instruction, the examples you include, and the format specification.

---

## What's Actually Happening

### Message Roles and Their Weight

Chat models accept a sequence of messages with roles: `system`, `user`, and `assistant`. The roles are not decorative — models are trained to treat system messages as higher-authority instructions that apply to the whole conversation, user messages as the human's current input, and assistant messages as prior model turns to continue from.

In practice:
- **System messages** set the frame: persona, rules, output format, what to do and not do. Put your core instructions here, not in the first user message.
- **User messages** provide the specific task and data for this turn.
- **Assistant messages** in the prompt (before the current turn) are few-shot examples — they show the model what its outputs should look like.

Models weight system message instructions more heavily than user message instructions. If you need to enforce a strict output format, the system message is where to specify it.

### Chain-of-Thought

For tasks requiring multi-step reasoning — math problems, logical deductions, code debugging, complex classification — telling the model to reason step by step before giving the final answer reliably improves accuracy. This works because:

1. Intermediate reasoning steps appear as tokens in context.
2. Subsequent tokens (including the final answer) are conditioned on those reasoning tokens.
3. The model has learned that correct answers follow correctly-stated reasoning.

The canonical instruction: "Think through this step by step before giving your final answer." Or, for structured tasks: "First reason about X, then produce JSON with your conclusion."

For latency-sensitive tasks, chain-of-thought adds tokens (and thus time and cost). There are now "reasoning models" (o1, o3, Claude extended thinking) that do chain-of-thought internally without emitting it to the output — useful when you want the benefit without the verbose output.

### Few-Shot Prompting

Including two to five worked examples of the desired input→output pattern in the prompt dramatically shifts the model toward your target format. Examples communicate things that are hard to describe: the exact JSON key names you want, the length and tone of summaries, the granularity of extracted entities.

Few-shot examples are typically formatted as alternating user/assistant messages before the actual task:

```
System: Extract entities as JSON.

User: "John Smith called from Acme Corp at 555-1234."
Assistant: {"name": "John Smith", "company": "Acme Corp", "phone": "555-1234"}

User: "Received a voicemail from Dr. Sarah Lee at BioNorth — her email is s.lee@bionorth.com."
Assistant: {"name": "Dr. Sarah Lee", "company": "BioNorth", "email": "s.lee@bionorth.com"}

User: [actual input]
```

The examples also implicitly specify what to do when fields are absent (omit the key, or include it as null) — things that are tedious to fully specify in prose.

### Structured Output

Getting reliable machine-parseable output from an LLM is a first-class engineering problem. Three approaches, in increasing reliability:

**1. Prose instruction:** "Output only valid JSON with this schema." Works reasonably well with strong models, fails on edge cases, fails more with weaker models. Requires post-hoc validation and retry logic.

**2. JSON mode / response_format:** An API parameter that tells the model to output valid JSON. Uses constrained decoding internally on some implementations. Still does not guarantee your specific schema — just syntactic JSON validity. Validate against your schema after receiving the response.

**3. Tool/function schema:** Ask the model to "call a function" with your schema as the tool definition. The model fills in the parameters. This approach leverages the model's training on function-calling data and tends to be more reliable than free-form JSON output for complex schemas.

For a panel company context — extracting structured respondent attributes from a conversational interview transcript — structured output is non-negotiable. You cannot hand-process 50,000 transcript extractions. Set up JSON mode or tool calling, validate every response against a Zod or Pydantic schema, and implement retry-on-validation-failure with an error message fed back to the model.

On the Claude API, the schema-enforcement approach looks like this — the response's text block is guaranteed valid JSON matching the schema, no prose-instruction fallback needed:

```python
response = client.messages.create(
    model="claude-opus-5", max_tokens=1024,
    output_config={"format": {"type": "json_schema", "schema": {
        "type": "object",
        "properties": {
            "name": {"type": "string"}, "email": {"type": "string"}, "company": {"type": "string"},
        },
        "required": ["name", "email", "company"],
        "additionalProperties": False,
    }}},
    messages=[{"role": "user", "content": business_card_text}],
)
```

### Prompt Iteration Discipline

Prompts degrade on edge cases you have not seen yet. The discipline:

1. Define a test set of 20–50 inputs covering normal, unusual, and adversarial cases before writing the prompt.
2. Write an initial prompt.
3. Run it against the test set, note failures.
4. Fix the prompt for the failures without breaking the passing cases.
5. Repeat until the test set passes.
6. Keep the test set — it is your regression suite.

Never iterate prompts on a single example. You will overfit to that example and break the others.

---

## The Workflow

**Step 1: Write the system message first.**
State role ("You are an expert data extractor"), task ("Extract contact information into JSON"), format ("Return only JSON, no markdown, no explanations"), and constraints ("If a field is not present, omit it").

**Step 2: Add few-shot examples in the conversation history.**
Include 2–3 worked examples as user/assistant pairs before the actual input. Cover normal cases and at least one edge case (missing field, ambiguous value).

**Step 3: Set temperature to 0 for structured tasks.**
Deterministic output is what you want when extracting structured data. Variance is the enemy.

**Step 4: Use JSON mode or tool calling.**
Enable the API's structured output feature. Do not rely on prose instruction alone.

**Step 5: Validate the output against your schema.**
Never trust raw model output as valid structured data. Parse it and validate. On failure, feed the validation error back to the model as a user message and retry once.

**Step 6: Test on a diverse set before deploying.**
Run your prompt on your test set. Measure pass rate. Aim for >95% before shipping; investigate every failure.

---

## Produce the Artifact

```markdown
## Structured Extraction Prompt

**Task:** Extract contact info (name, email, company) from business card text.

**System message:**
[Your full system message]

**Few-shot examples used:**
- Example 1: [input] → [expected JSON]
- Example 2: [input] → [expected JSON]

**Test set results (10 inputs):**
| Input | Expected | Got | Pass? |
|-------|----------|-----|-------|
| ... | ... | ... | ✓/✗ |

**Pass rate:** X/10

**Failures and fixes:**
[For each failure: what went wrong, how you changed the prompt to fix it]

**Final prompt (full text):**
[The prompt that achieved 10/10]
```

---

## Pitfalls

**Pitfall 1: Instructions in the user message instead of system message.**
The tell: your core format and behavior instructions are in the first user turn. This works until a multi-turn conversation dilutes them — the model has more recent user-turn context pushing against your original instructions. Fix: move core instructions to the system message.

---

**Pitfall 2: Relying on "please output valid JSON" alone.**
The tell: 90% of the time you get valid JSON; 10% of the time you get JSON wrapped in markdown code blocks, or prose with JSON embedded, or malformed JSON. Your parser crashes. Fix: use JSON mode or tool calling. Always validate. Always have retry logic.

---

**Pitfall 3: Iterating on one example.**
The tell: you tune the prompt until one test case works perfectly, ship it, and then watch it fail on inputs you had not seen. Fix: maintain a test set. Run every prompt version against it. Treat each failure as a test case to add, not just a prompt to tweak.

---

**Pitfall 4: Including contradictory instructions.**
The tell: "Be concise" in one part of the system message and "Provide comprehensive detail" in another. Models handle contradictions inconsistently — sometimes they follow one instruction, sometimes the other, sometimes they average. Fix: audit your prompts for internal contradictions. Be specific about what you want ("Respond in 2–3 sentences") rather than vague qualifiers ("Be concise").

---

**Pitfall 5: Not specifying null/missing field behavior.**
The tell: your extraction prompt works great when all fields are present, but when a field is absent, the model sometimes invents plausible-sounding values (hallucination), sometimes omits the key, sometimes returns null. You do not know which to expect. Fix: explicitly state "If a field is not present in the text, omit it from the JSON" or "If a field is not present, set it to null."

---

## Terms Used

- **System message**: The first message in a chat conversation in the `system` role. Sets behavior, persona, format, and constraints for the full session.
- **Few-shot prompting**: Including worked examples (input→output pairs) in the prompt to demonstrate the target behavior.
- **Chain-of-thought (CoT)**: Asking the model to reason step by step before giving a final answer, improving accuracy on multi-step tasks.
- **JSON mode**: An API parameter that constrains model output to syntactically valid JSON.
- **Constrained decoding**: Restricting the token sampling distribution to only tokens that produce valid continuations of a target structure.
- **Structured output**: Any output format (JSON, XML, a specific template) designed to be machine-parsed rather than human-read.
- **Prompt injection**: When malicious content in the context attempts to override the system prompt's instructions. Covered in depth in L09.
- **Temperature**: Sampling parameter controlling output randomness. Set to 0 for structured tasks.
- **Validation**: Parsing and schema-checking the model's structured output to confirm it matches expectations before using it.

---

## Going Deeper

**Read:** Anthropic's prompt engineering documentation and OpenAI's prompt engineering guide — both are maintained and reflect current best practices. The key patterns are consistent across providers.

**Read:** "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" (Wei et al., 2022) — the original paper. Short and readable.

**Practice:** Take a task you currently do with a model and deliberately set up a 20-example test set before changing the prompt. Run it, break the prompt three different ways, and observe which changes help vs. hurt across the full set.

**Bridge to L03 — Model Selection:**
Now that you can write a reliable prompt, the next question is: which model runs it? The difference between a $0.002/1K token model and a $0.015/1K token model might be irrelevant for a hobby project and existential for a product with a million calls per day. L03 gives you the framework to make that call systematically.
