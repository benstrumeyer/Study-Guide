# Deterministic Metrics: Exact-Match to Semantic Similarity
> Code-based scorers are fast, cheap, and reproducible — but each one is blind to a specific kind of correctness, and picking the wrong one silently passes broken output.

**Tier:** 5/10 - Intermediate — Deterministic Metrics | **Lesson handle:** `deterministic-metrics`

## Intuition

Picture a metal detector at airport security. It doesn't know what a gun looks like — it knows what metal sounds like. It will beep at your belt buckle and stay silent for a ceramic knife. It is fast, cheap, and runs on every single passenger without getting tired. That's the deal you make with a deterministic metric: you trade a narrow, mechanical definition of "correct" for speed and repeatability, and you accept that the detector has a specific shape of blind spot you must know in advance.

Deterministic metrics are code — no model call, no randomness, no token cost. String equality, a regex, a JSON schema validator, a cosine-similarity calculation between two embedding vectors. Given the same two inputs, they return the same score every time, forever. That determinism is the whole point: it's what lets you run them thousands of times a day in CI without worrying that the scorer itself introduced noise into your regression signal (the LLM-as-judge lesson, #6, covers the metric that trades this determinism for judgment).

The trap is treating "deterministic" as a synonym for "correct." A deterministic metric is only as good as the notion of correctness it encodes, and every one of them encodes a *narrow* notion. Exact-match cannot tell you that "12" and "twelve" mean the same thing. A JSON schema validator cannot tell you the JSON is well-formed but the *values* are wrong. Cosine similarity between embeddings cannot tell you that two sentences are similar in topic but opposite in polarity ("the flight was on time" vs. "the flight was not on time" sit close together in embedding space). The skill in this lesson isn't running the metric — it's picking the metric whose blind spot doesn't matter for the thing you're testing, and knowing by name what that blind spot is before you trust the number it gives you.

## What's actually happening

Every deterministic metric answers a different question, and the questions are not interchangeable:

**Exact match** asks: "Is the output byte-for-byte identical to the expected output?" This is a binary yes/no. It's the right tool when the output space is genuinely closed and small — a classification label ("spam" / "not spam"), a routing decision, a single extracted field with one canonical form. It is the wrong tool the instant there's more than one valid way to phrase a correct answer, because it will fail correct outputs just as readily as it catches wrong ones — and a metric that punishes correct answers trains you to distrust your own eval.

**Normalized match** is exact match with a cleanup pass first: lowercase, strip whitespace, collapse punctuation, maybe sort list elements or round numbers before comparing. It rescues exact match from being pointlessly brittle about formatting that doesn't matter. The judgment call is deciding what normalization is *safe* — trimming trailing whitespace never changes meaning; lowercasing a proper noun sometimes does ("Apple" the company vs. "apple" the fruit). Every normalization step you add is a small, explicit claim about what doesn't matter, and that claim belongs in a comment, not buried in a regex.

**Schema/structural validation** asks a completely different question than either match variant: "Is the output shaped correctly?" — valid JSON, required keys present, types correct, enum values within the allowed set. This is essential for anything downstream that will parse the output programmatically, because a beautifully correct answer in malformed JSON is worse than a wrong answer in valid JSON — it crashes your pipeline instead of degrading gracefully. But schema validation is orthogonal to content correctness. `{"status": "approved", "amount": 50000}` and `{"status": "approved", "amount": 5}` are both perfectly schema-valid, and only one might be right.

**Embedding cosine similarity** asks: "Are these two texts about the same thing, in roughly the same way?" You embed both the model's output and the reference answer into vectors and measure the angle between them (cosine of that angle, ranging roughly from -1 to 1, with 1 meaning identical direction). This is the tool for open-ended generation where there's no single correct phrasing — summaries, explanations, paraphrases — because it tolerates rewording that exact-match can't. Its blind spot is that embedding closeness tracks *topic and register*, not *truth value* or *instruction-following*. A summary that inverts the key number, a response that's semantically on-topic but ignores an explicit instruction ("respond in exactly one sentence"), or two texts that share vocabulary while disagreeing on the fact — cosine similarity can score all of these as "close."

The throughline: none of these metrics know what you actually care about. They know what they were built to measure. Your job is matching the metric's narrow question to the property you're actually trying to verify, and never asking one metric to answer a question it structurally cannot answer.

```mermaid
flowchart TD
    A["What am I checking?"] --> B{"Closed answer<br/>set, one valid<br/>phrasing?"}
    B -->|Yes| C["Exact / normalized match"]
    B -->|No| D{"Does structure/shape<br/>matter for downstream<br/>parsing?"}
    D -->|Yes| E["Schema validation<br/>+ another metric for content"]
    D -->|No| F{"Open-ended text,<br/>many valid phrasings?"}
    F -->|Yes| G["Embedding cosine similarity"]
    F -->|No| H["Reconsider — may need<br/>LLM-as-judge (Lesson 6)"]
```
**Caption: the choice of metric follows from the shape of the correct-answer space, not from convenience.**

> **Common misconception:** "Semantic similarity is the safe default because it's more forgiving than exact match." It's the opposite of safe as a default — forgiving is exactly what makes it blind to the specific-fact errors that matter most (wrong number, flipped polarity, dropped instruction). Reach for it only when you've confirmed the failure modes you care about are paraphrase-shaped, not fact-shaped.

## The workflow (copy this)

1. **Name the failure mode before picking the metric.** Write down, in one sentence, what "wrong" looks like for this specific eval case. "Wrong" = extracted the wrong ZIP code → exact match. "Wrong" = returned invalid JSON that crashes the parser → schema check. "Wrong" = summary omits the central complaint → semantic similarity, probably paired with a keyword or entity check.

2. **Pick the cheapest metric that can detect that failure mode.** Cheapest here means: fewest external dependencies, fastest to run, easiest to explain to a teammate who has to debug a red CI run at 6pm. Exact match beats schema validation beats embedding similarity in cost and explainability, in that order — only move down the list when the cheaper option structurally can't see the failure you named in step 1.

3. **Normalize deliberately, and write down every normalization rule.** If you lowercase, strip punctuation, round floats, or sort arrays before comparing, put a one-line comment next to each rule saying why it's safe. This turns "why did this pass" into a five-second lookup instead of an archaeology dig.

4. **Set a similarity threshold empirically, not by intuition.** For cosine similarity, don't guess "0.8 sounds like a good bar." Run the metric against a small set of outputs you've hand-labeled as clearly-good and clearly-bad, look at where the two score distributions separate, and set the threshold in that gap. Revisit it — thresholds tuned against one embedding model don't transfer if you change embedding models.

5. **Combine metrics instead of picking one.** A single field extraction case often needs schema validation (is it valid JSON) AND normalized match (is the value right) AND maybe a range check (is the number plausible). Layering cheap, narrow checks usually beats reaching for one expensive, broad one — each layer catches a failure the others structurally cannot.

6. **Log which metric caught (or missed) every failure you find in production.** When a real bug slips through the eval suite, note which metric should have caught it and didn't, and why. That log is what turns "we have some metrics" into "we know precisely what each metric is for" — and it's your primary input for lesson #4's fixed-bug regression cases.

## Produce the artifact

Build a small scorer module with one function per metric, each returning a score plus *why* — not just a number. A bare `0.73` tells you nothing when you're staring at a failing CI run.

```python
# scorers.py
import json
import re

def exact_match(output: str, expected: str) -> dict:
    passed = output == expected
    return {"metric": "exact_match", "score": 1.0 if passed else 0.0, "passed": passed}

def normalized_match(output: str, expected: str) -> dict:
    def normalize(s: str) -> str:
        s = s.strip().lower()
        s = re.sub(r"\s+", " ", s)
        s = re.sub(r"[^\w\s]", "", s)  # strip punctuation — safe for this task, not for code output
        return s
    passed = normalize(output) == normalize(expected)
    return {"metric": "normalized_match", "score": 1.0 if passed else 0.0, "passed": passed}

def schema_valid(output: str, required_keys: list[str], enum_fields: dict[str, list] = None) -> dict:
    enum_fields = enum_fields or {}
    try:
        data = json.loads(output)
    except json.JSONDecodeError as e:
        return {"metric": "schema_valid", "score": 0.0, "passed": False, "reason": f"invalid JSON: {e}"}
    missing = [k for k in required_keys if k not in data]
    if missing:
        return {"metric": "schema_valid", "score": 0.0, "passed": False, "reason": f"missing keys: {missing}"}
    for field, allowed in enum_fields.items():
        if field in data and data[field] not in allowed:
            return {"metric": "schema_valid", "score": 0.0, "passed": False,
                     "reason": f"{field}={data[field]!r} not in {allowed}"}
    return {"metric": "schema_valid", "score": 1.0, "passed": True}

def cosine_similarity(vec_a: list[float], vec_b: list[float]) -> float:
    dot = sum(a * b for a, b in zip(vec_a, vec_b))
    mag_a = sum(a * a for a in vec_a) ** 0.5
    mag_b = sum(b * b for b in vec_b) ** 0.5
    return dot / (mag_a * mag_b) if mag_a and mag_b else 0.0

def semantic_similarity(output_embedding: list[float], expected_embedding: list[float], threshold: float = 0.80) -> dict:
    score = cosine_similarity(output_embedding, expected_embedding)
    return {"metric": "semantic_similarity", "score": score, "passed": score >= threshold, "threshold": threshold}
```

Wire these into the harness from lesson #2 by attaching one or more scorer functions to each golden-set case, so a single test case can require, say, `schema_valid` AND `normalized_match` on one field AND `semantic_similarity` on another. The harness reports each metric's result separately per case — never collapse multiple metrics into one pass/fail bit, because when something breaks you need to know *which* narrow question failed, not just that the case did.

## Pitfalls

- **Using cosine similarity as a catch-all "is it good" score.** It measures topical/semantic closeness, not correctness, not instruction-following, not factual accuracy. Pair it with a fact- or instruction-specific check whenever those matter, which is most of the time.
- **Trusting a threshold you picked by vibes.** "0.85 feels right" is exactly the vibes-testing failure mode from lesson #1, just relocated into a number. Calibrate against hand-labeled examples (step 4 above) and re-calibrate whenever the embedding model changes.
- **Over-normalizing until the match becomes meaningless.** If you strip so much punctuation and casing that "not approved" and "approved" would normalize to the same string were it not for the word "not," you've built a metric that can't tell rejection from approval. Every normalization rule needs a reason that survives being said out loud.
- **Schema-valid used as a proxy for content-correct.** These are independent properties. Report them independently and never let a passing schema check imply the values inside are right.
- **Forgetting that embedding models version.** Swapping the embedding model that generates your similarity vectors changes the geometry of the space — old thresholds and even relative rankings can shift. Treat an embedding-model change like a prompt or LLM-model change: it needs its own recalibration pass (this connects directly to lesson #9, tracking versions and drift).
- **One metric, one number, no reason string.** A scorer that returns `False` with no explanation forces someone to re-run the case by hand to find out why. Always return the reason alongside the verdict.
- **Applying exact/normalized match to genuinely open-ended output.** If there are legitimately many correct phrasings, exact match will show a wall of false failures, and the team will learn to ignore red CI — the single most damaging outcome a flaky-feeling eval suite can produce.

## Terms used

- **Exact match** — output must be identical, character-for-character, to the expected string.
- **Normalized match** — exact match after a defined cleanup pass (case, whitespace, punctuation, ordering) makes both sides comparable.
- **Schema validation** — checking that structured output (typically JSON) parses and matches an expected shape: required fields present, correct types, values within allowed enums.
- **Embedding** — a numeric vector representation of text produced by a model, positioned so that texts with similar meaning sit closer together in the vector space.
- **Cosine similarity** — a measure of the angle between two vectors, used to score how close two embeddings are; ranges roughly from -1 (opposite) to 1 (identical direction), independent of vector length.
- **Blind spot** — the category of real error a given metric is structurally incapable of detecting, regardless of how well-tuned it is.
- **Calibration** — the process of setting a metric's threshold or interpretation against a set of examples with known, human-agreed correctness.

## Going deeper

- Look up **BLEU** and **ROUGE**, the classic n-gram overlap metrics from machine translation and summarization research — they're deterministic, cheap, and share the same core weakness as exact match: they penalize valid rewording. Understanding why the NLP field moved away from leaning on them alone toward embedding- and model-based scoring is useful context for why this lesson's metrics aren't the end of the story (lesson #6 picks up where they leave off).
- Read into how your embedding provider computes and documents its embeddings — dimensionality, intended similarity metric (cosine vs. dot product), and any stated guidance on what kinds of similarity the model was trained to capture. Providers differ, and using the wrong distance function for a given embedding model can silently produce meaningless scores.
- Explore **Levenshtein / edit distance** as a middle ground between exact match and semantic similarity — useful for near-miss string errors (typos, off-by-one formatting) where you want partial credit that pure exact-match can't give but full embedding machinery is overkill for.

## Check yourself

<details><summary>Answers</summary>

1. **Why is embedding cosine similarity a poor sole check for a task where getting a number exactly right matters?**
   Because embeddings encode topical/semantic closeness, not exact factual content — two texts can be highly similar in embedding space while disagreeing on the one number that determines correctness (or even having opposite polarity, like "approved" vs. "not approved").

2. **You're evaluating a classifier that outputs one of five fixed category labels. Which metric should you reach for first, and why not semantic similarity?**
   Normalized (or exact) match — the answer space is closed and small, so there's no ambiguity to resolve. Semantic similarity would introduce a threshold judgment call and float-precision noise into a question that has a clean binary answer.

3. **What's the difference between what schema validation tells you and what normalized match tells you, and why do you often need both?**
   Schema validation tells you the output is shaped correctly (valid JSON, required keys, right types). Normalized match tells you a given field's value is correct. A response can pass one and fail the other — valid JSON with a wrong value, or the right value embedded in malformed JSON — so checking only one lets real failures through.

4. **Why shouldn't you set a semantic-similarity threshold by intuition?**
   Because intuition about what a cosine-similarity number "should" mean doesn't map reliably to actual output quality — the only reliable way to know where good and bad outputs separate is to score a hand-labeled set and read the threshold off the real distribution, and that threshold must be re-checked whenever the embedding model changes.

5. **Name one normalization rule that would be safe for a free-text summary eval but unsafe for a code-generation eval, and explain why.**
   Lowercasing. In free text, "Approved" and "approved" mean the same thing, so lowercasing before comparison is safe. In generated code, case is often semantically load-bearing (variable names, class names, keywords) — lowercasing could make genuinely different code compare as equal.

</details>

## TL;DR

| Metric | Answers | Blind spot |
|---|---|---|
| Exact match | Is the output byte-identical? | Any valid rewording fails it |
| Normalized match | Is it identical after safe cleanup? | Only as safe as your normalization rules |
| Schema validation | Is the output correctly shaped? | Says nothing about whether the values are right |
| Embedding cosine similarity | Are these two texts about the same thing? | Blind to factual accuracy, polarity, and instruction-following |

- Deterministic metrics trade judgment for speed, cost, and reproducibility — that's the whole value proposition.
- Every metric answers one narrow question; know the question before you trust the number.
- Match the metric to the shape of the correct-answer space: closed and single-form → match; structural correctness matters → schema; open-ended paraphrase → semantic similarity.
- Layer cheap, narrow checks rather than reaching for one broad one — each layer catches what the others structurally can't.
- Calibrate similarity thresholds against hand-labeled examples, not intuition, and recalibrate when the embedding model changes.
- Always return a reason alongside a pass/fail verdict — a bare number can't be debugged.
- When failures are fact-shaped or judgment-shaped rather than paraphrase-shaped, deterministic metrics aren't enough — that's what LLM-as-judge (lesson #6) is for.
