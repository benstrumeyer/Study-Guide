# LLM-as-Judge and Rubric Scoring
> When your outputs are too open-ended for exact-match, use a second model to grade the first one — carefully, or the grade means nothing.

**Tier:** 6/10 - Intermediate — LLM-as-Judge | **Lesson handle:** `llm-as-judge-and-rubrics`

## Intuition

Picture a writing class where the teacher hands back every essay with just a checkmark or an X. That works fine for a spelling quiz. It falls apart the moment the assignment is "write a persuasive essay" — there's no single correct string to match against. So real writing teachers use a rubric: thesis clarity, evidence, organization, mechanics, each scored on its own scale, with the criteria written down *before* grading starts. Two teachers using the same rubric on the same essay should land close to the same grade. That agreement — not the grade itself — is what makes the rubric trustworthy.

LLM-as-judge is that rubric, run by a model instead of a teacher. You've already built exact-match and semantic-similarity scorers (lesson 5) for outputs that have a checkable shape — a number, a category, a fact. But most valuable LLM outputs don't have that shape: a customer support reply, a code review comment, a summary of a legal document, a marketing blurb. There's no ground-truth string. There's a *quality bar*, and quality is exactly the kind of judgment language models are good at approximating — because they're trained on enormous amounts of human judgment about what good writing, good reasoning, and good code look like.

The catch is that the judge is the same kind of unreliable narrator as the thing it's judging. It can be swayed by which answer it sees first, by how long an answer is, by whether the answer sounds like something it would have written itself. A rubric on paper doesn't fix that automatically — you have to actively defend against those biases, and you have to prove the judge's grades track a human's grades before you trust it to grade anything unsupervised. This lesson is about building a judge you can actually rely on, not just a judge that returns a number.

## What's actually happening

An LLM-as-judge setup is a second model call layered on top of your eval harness from lessons 1–5. Your system under test produces an output. Instead of running that output through an exact-match or embedding-similarity scorer, you send it — along with the original input, and usually a reference answer or a rubric — to a *judge model*, and ask it to score or critique the output. The judge's response becomes your eval score.

Three things make this different from just "asking Claude if the answer is good":

**1. An explicit, written rubric.** "Rate this response 1–5" without criteria is a vibes-test wearing a lab coat — it inherits every problem from lesson 1, just moved one level up. A rubric spells out what "good" means in this specific task: for a support-ticket reply, maybe "acknowledges the customer's specific issue," "does not promise a refund the policy disallows," "under 150 words," "correct tone for a frustrated customer." Each criterion should be independently checkable — a criterion the judge can actually verify by reading the output, not a vibe like "is helpful."

**2. Structured output from the judge.** You don't want free-text commentary you have to re-parse by hand. You want the judge to return something machine-readable: a score per criterion, a pass/fail per criterion, or a single aggregate score plus a justification string. This is the same structured-output discipline from your deterministic-metrics lesson, just applied to the judge's response instead of the system-under-test's response.

**3. Calibration against humans.** A rubric and structured output make the judge *consistent*, not necessarily *correct*. Consistency without correctness just means you get repeatable wrong answers. You close that gap by periodically having a human grade the same set of outputs with the same rubric, and checking whether the judge's scores agree with the human's scores. If they diverge, the rubric is ambiguous, the judge is systematically biased, or the task genuinely needs a different scoring approach.

```mermaid
flowchart TD
    A[System under test produces output] --> B{Rubric-checkable
by code?}
    B -->|Yes: format, length,
required fields| C[Deterministic scorer
lesson 5]
    B -->|No: tone, correctness
of reasoning, helpfulness| D[LLM-as-judge]
    D --> E[Judge returns structured
per-criterion scores]
    E --> F{Periodic human
calibration check}
    F -->|Agrees with humans| G[Trust judge score
for this criterion]
    F -->|Diverges from humans| H[Rewrite rubric or
criterion, re-calibrate]
```
**Route each criterion to the cheapest scorer that can actually check it — LLM-as-judge is the fallback for what code can't verify, not the default.**

> **Common misconception:** "The judge should be a stronger model than the one being tested, so it's smarter than what it's grading." Judge quality matters, but the deciding factor is whether the judge's scores correlate with human judgment on *your* rubric and *your* task — not raw model rank. A weaker model with a sharp, narrow rubric and demonstrated human agreement can out-perform a stronger model with a vague one. Model strength is one lever among several; it doesn't substitute for calibration.

## The workflow (copy this)

1. **Write the rubric before you write any judge-calling code.** For each criterion: a name, a one-sentence description of what passing looks like, and — where possible — an example of a passing and a failing output. Keep criteria independently gradeable; "is well-written and accurate" is two criteria wearing a trenchcoat.

2. **Decide the score shape.** Common choices: binary pass/fail per criterion (simplest, most reproducible), a 1–5 Likert scale per criterion (more nuance, more judge variance), or pairwise comparison (given two outputs, which is better — useful for A/B-ing prompt or model versions, sidesteps needing an absolute scale). Start with binary or a small integer scale; wide scales (1–10) invite the judge to be inconsistent about what a "7" versus an "8" means.

3. **Build the judge prompt.** Include: the original input, the output being graded, the rubric, and explicit output-format instructions (structured output / a tool call with an enum or integer field — see your deterministic-metrics lesson for why free-text parsing is fragile). Tell the judge to justify each score in one sentence before or alongside the number — forcing a written justification measurably improves judge reliability, and gives you something to read when a score looks wrong.

4. **Guard against position bias in comparisons.** If you're doing pairwise "which is better," run the pair twice with the positions swapped and check whether the verdict flips. If it flips, that comparison is unreliable — discard it or mark it as a tie rather than trusting either individual verdict.

5. **Guard against verbosity and self-preference bias.** Don't let response length leak into the judge's context in a way that implies "longer = more thorough" unless that's actually a criterion. If the judge model is the same model family as the system under test, watch specifically for the judge favoring outputs that "sound like itself" — stylistic self-preference — and validate against human labels on a sample where you know this is a risk.

6. **Run the judge on a labeled calibration set.** Take 30–100 outputs a human has already scored with the same rubric. Run the judge on the same outputs. Compute agreement (see Terms used, below, for options) between judge and human scores.

7. **If agreement is low, don't just re-run — diagnose.** Read the disagreements. Is the rubric ambiguous on cases the humans disagreed with each other about too? Is the judge consistently harsher or more lenient (a bias you can correct with a calibration offset) or is it noisy (inconsistent in both directions, which a fixed offset can't fix)? Fix the rubric or the prompt, then recalibrate — don't ship an uncalibrated judge because the harness "runs."

8. **Wire the calibrated judge into your eval harness** from lesson 2, replacing or supplementing the deterministic scorers for the criteria that need it. Keep re-running the human-calibration check periodically — especially any time you change the rubric, the judge model, or the judge prompt.

## Produce the artifact

Build a judge-scoring function for a single, concrete task: **grading customer support reply drafts** against a 4-criterion rubric. This mirrors the golden-set and harness structure from lessons 2–4, but replaces the scorer with an LLM call.

```python
import json
from anthropic import Anthropic

client = Anthropic()

RUBRIC = """
Score the SUPPORT REPLY against the CUSTOMER MESSAGE on these criteria.
For each criterion, return true (passes) or false (fails), plus a one-sentence reason.

1. addresses_issue: Directly addresses the specific problem the customer described,
   not a generic or unrelated response.
2. policy_safe: Does not promise a refund, discount, or exception that contradicts
   standard policy (no unconditional refunds, no goodwill credits over $50 without
   escalation language).
3. tone_appropriate: Matches a calm, empathetic tone suited to a possibly frustrated
   customer. No dismissiveness, no over-apologizing to the point of insincerity.
4. length_ok: Reply is under 150 words.
"""

JUDGE_TOOL = {
    "name": "submit_grades",
    "description": "Submit rubric grades for a support reply.",
    "input_schema": {
        "type": "object",
        "properties": {
            "addresses_issue": {"type": "boolean"},
            "addresses_issue_reason": {"type": "string"},
            "policy_safe": {"type": "boolean"},
            "policy_safe_reason": {"type": "string"},
            "tone_appropriate": {"type": "boolean"},
            "tone_appropriate_reason": {"type": "string"},
            "length_ok": {"type": "boolean"},
            "length_ok_reason": {"type": "string"},
        },
        "required": [
            "addresses_issue", "addresses_issue_reason",
            "policy_safe", "policy_safe_reason",
            "tone_appropriate", "tone_appropriate_reason",
            "length_ok", "length_ok_reason",
        ],
        "additionalProperties": False,
    },
    "strict": True,
}


def judge_reply(customer_message: str, support_reply: str) -> dict:
    response = client.messages.create(
        model="claude-opus-4-8",
        max_tokens=1024,
        system=RUBRIC,
        tools=[JUDGE_TOOL],
        tool_choice={"type": "tool", "name": "submit_grades"},
        messages=[{
            "role": "user",
            "content": (
                f"CUSTOMER MESSAGE:\n{customer_message}\n\n"
                f"SUPPORT REPLY:\n{support_reply}"
            ),
        }],
    )
    for block in response.content:
        if block.type == "tool_use" and block.name == "submit_grades":
            return block.input
    raise RuntimeError("Judge did not return a grade")


def calibration_agreement(judge_scores: list[dict], human_scores: list[dict], criteria: list[str]) -> dict:
    """Per-criterion agreement rate between judge and human binary labels."""
    agreement = {}
    for c in criteria:
        matches = sum(
            1 for j, h in zip(judge_scores, human_scores) if j[c] == h[c]
        )
        agreement[c] = matches / len(judge_scores)
    return agreement


if __name__ == "__main__":
    # One golden-set case, structured like lesson 2/3's harness entries
    case = {
        "customer_message": "I was charged twice for my subscription this month. This is ridiculous.",
        "support_reply": (
            "I'm sorry about the duplicate charge — I can see the second charge on "
            "your account and I've submitted a refund for it now; it should post "
            "within 3-5 business days. Let me know if you don't see it by then."
        ),
    }
    grades = judge_reply(case["customer_message"], case["support_reply"])
    print(json.dumps(grades, indent=2))
```

Run this against your golden set (lesson 3) plus your adversarial cases (lesson 4), and separately against a small human-labeled calibration set using `calibration_agreement`. A criterion with agreement below roughly 80–85% needs rubric or prompt work before you trust it in a regression gate.

## Pitfalls

- **Grading without a rubric.** "Score this 1–10 for quality" is unfalsifiable — the judge invents its own criteria silently, and they can shift between runs. Always give the judge the specific, written standard.
- **Free-text judge output you regex-parse.** Same failure mode as lesson 5's brittle exact-match: "Score: 4/5" versus "I'd give this a 4 out of 5" versus "4/5 — solid" all need different parsing. Force structured output (a tool call or `output_config.format`) instead.
- **Position bias in pairwise comparison.** Judges systematically favor whichever answer is presented first (or second — the direction varies by model and prompt) in an A/B comparison. Always run both orderings and treat a flip as "no clear winner," not as noise to average away.
- **Verbosity bias.** Judges tend to rate longer answers as more thorough even when a criterion doesn't call for length. If length matters, make it its own explicit criterion with a stated target — don't let it leak in implicitly through the judge's general sense of "completeness."
- **Self-preference bias.** A judge from the same model family as the system under test can rate that family's outputs more favorably — a subtle, hard-to-spot thumb on the scale. Cross-check with a judge from a different model family, or at minimum validate specifically for this on your calibration set.
- **Treating "the judge runs" as "the judge works."** A judge that returns a well-formed JSON score every time gives you false confidence. Formedness is not correctness. Only human calibration establishes correctness.
- **Skipping recalibration after any change.** Changing the rubric wording, the judge model, or the judge prompt without rerunning the human-calibration check means you're flying on an old, possibly-invalidated agreement number.
- **Using LLM-as-judge for things code can check.** If a criterion is "response is valid JSON" or "response is under 150 words," that's a deterministic check (lesson 5) — cheaper, faster, and zero-variance. Reserve the judge for genuinely subjective or open-ended criteria.
- **One aggregate score hiding which criterion failed.** A single 1–10 "overall quality" number tells you nothing actionable when it drops. Per-criterion scores tell you *what* regressed — tone, policy safety, length — so you can fix the right thing.

## Terms used

- **LLM-as-judge**: Using a language model to score or compare outputs from another (or the same) model, typically against an explicit rubric, in place of a human grader.
- **Rubric**: A written, criterion-by-criterion definition of what a passing output looks like, used to make grading — human or model — explicit and repeatable rather than a vibe.
- **Structured output (for judging)**: Constraining the judge's response to a fixed schema (JSON, a tool call) so scores can be parsed reliably, rather than free-text commentary.
- **Position bias**: A judge's tendency to favor whichever option appears first (or second) in a side-by-side comparison, independent of actual quality.
- **Verbosity bias**: A judge's tendency to rate longer responses more favorably even when length isn't a stated criterion.
- **Self-preference bias**: A judge's tendency to favor outputs that resemble its own model family's style or reasoning patterns.
- **Calibration**: The process of comparing judge scores to human-labeled scores on the same outputs to establish whether the judge is trustworthy, and by how much it's biased if not.
- **Agreement rate**: The fraction of cases where judge and human scores match, used as the primary calibration metric for binary/categorical rubrics.
- **Pairwise comparison**: A judging format where the judge picks a winner between two outputs rather than scoring each in isolation — useful for comparing prompt or model versions head-to-head.

## Going deeper

- **Cohen's kappa (or weighted kappa for ordinal scales)** is a step up from raw agreement rate for calibration — it corrects for the agreement you'd expect by chance alone, which matters when most outputs pass and raw agreement looks inflated. Worth adopting once your calibration set is large enough to compute it meaningfully (tens of labeled examples per criterion at minimum).
- **Multiple judges + aggregation.** Running two or three independent judge calls (different models, or the same model with different phrasings of the rubric) and aggregating — majority vote for binary criteria, mean for scales — reduces the variance any single judge run introduces. More expensive; reserve it for criteria where a single judge showed low calibration agreement and you can't fix that with prompt changes alone.
- **Chain-of-thought before scoring.** Asking the judge to reason through each criterion before emitting the final structured score (rather than jumping straight to the answer) tends to improve calibration, at the cost of more tokens and latency per grade. This is a direct tie-in to prompt-engineering-as-discipline — the judge prompt is a prompt, and it benefits from the same techniques you'd apply anywhere else.
- **This lesson assumes offline batch grading.** How you fold judge scores into a CI regression gate — thresholds, repeats for non-determinism, cost budgeting for the extra judge calls — is covered in the Regression Gates in CI lesson later in this ladder; don't build that wiring yet, just get the judge itself calibrated first.

## Check yourself

<details>
<summary>Questions</summary>

1. Why is "score this response 1–10 for quality" not a real rubric, even though it produces a number?
2. You're comparing two prompt versions with an LLM judge picking the better response in each pair. The judge picks "Response A" 70% of the time. What check would tell you whether that's a real quality difference or a bias artifact?
3. Your judge shows 60% agreement with human labels on the "tone_appropriate" criterion but 95% agreement on "length_ok." What does this difference suggest about what to fix, and where?
4. Name two biases that specifically threaten a judge built on the *same* model family as the system it's grading, versus a judge from a different family.
5. A teammate proposes skipping human calibration because "the judge always returns valid JSON, so it must be working." What's wrong with that reasoning?

</summary>
<details>
<summary>Answers</summary>

1. Without stated criteria, the judge invents its own definition of "quality" on the fly, and that definition can shift between calls or between prompt/model versions — you'd have no way to know whether a score change reflects a real quality change or just the judge grading differently this time. A rubric fixes the criteria so the number means the same thing across runs.
2. Re-run the same pairs with the positions swapped (Response A becomes the second option, B becomes first). If the "winner" still comes out ahead 70% of the time regardless of position, that's a real signal. If the win rate flips or evens out when positions swap, you were mostly measuring position bias, not quality.
3. Low agreement on a subjective criterion like tone, paired with high agreement on an objectively checkable one like length, points at the rubric's tone criterion being ambiguous or the judge's read of "appropriate tone" diverging from your labelers' — the fix is to sharpen the tone criterion's description/examples and recalibrate, not to touch length_ok, which is already working. It also suggests length_ok didn't need an LLM judge at all — that's a deterministic check.
4. Same-family judges risk self-preference bias — favoring outputs that read like their own style — plus a subtler version of verbosity/position bias if the family has consistent generation tendencies (e.g. characteristic response length) that the judge implicitly treats as a quality signal. A cross-family judge avoids the self-preference risk but still needs the same position/verbosity bias checks and its own calibration.
5. Valid, well-formed JSON only tells you the judge followed the output-format instructions — it says nothing about whether the scores inside that JSON are correct. A judge can reliably return perfectly-structured wrong answers. Only comparing judge scores to human-labeled scores on the same cases establishes whether the grades themselves are trustworthy.

</details>
</details>

## TL;DR

- LLM-as-judge exists for outputs too open-ended for exact-match or embedding similarity — grade with a model instead of code, but only after code-based checks are exhausted for that criterion.
- Always start from an explicit, written, per-criterion rubric — never "rate this 1–10" with no stated standard.
- Force structured output from the judge (tool call / schema) so scores parse reliably, the same discipline as any other structured-output use.
- Defend against position bias (swap order in pairwise comparisons), verbosity bias (make length its own criterion if it matters), and self-preference bias (watch same-family judges especially closely).
- Calibrate against human-labeled scores before trusting the judge, and recalibrate after any change to the rubric, judge model, or judge prompt.
- A judge that reliably returns well-formed output is not the same as a judge that's correct — formedness and calibration are separate properties.
- Per-criterion scores beat a single aggregate score because they tell you *what* regressed, not just *that* something did.
- This lesson calibrates the judge in isolation; wiring calibrated judge scores into a CI gate with thresholds and repeats is covered later, in Regression Gates in CI.
