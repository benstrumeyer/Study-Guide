# Your First Eval Harness
> A list of inputs with expected outputs, run in a loop for a pass/fail count, is a test file for model behavior.

**Tier:** 2/10 - Beginner - First Harness | **Lesson handle:** `your-first-eval-harness`

## Intuition

You already know how to write a test file for deterministic code. You give a function some inputs, you assert on the outputs, and a runner tells you red or green. An eval harness for an LLM feature is the same idea wearing a slightly different coat: you give the model (or the pipeline in front of it) some inputs, you check the outputs against something you decided in advance, and you get a number back instead of just a feeling.

The reason this deserves its own lesson, separate from "why vibes-testing fails," is that knowing vibes-testing is broken doesn't tell you what to build instead. Beginners who accept the vibes-testing critique often still don't know what a minimal eval actually looks like, so they either do nothing (back to vibes) or over-engineer a system with embeddings, LLM judges, and CI gates before they've written a single test case. This lesson is the smallest thing that could possibly work: a flat list of cases, a loop, a scorer, a count. That's it. Everything in the rest of this guide — golden sets, adversarial cases, semantic similarity, LLM-as-judge, CI gates, drift tracking — is this same skeleton with better-chosen cases and smarter scorers bolted on. If you understand this lesson, you understand the shape of every eval system you'll ever build.

## What's actually happening

Strip an eval harness down to its irreducible parts and you get four things:

1. **A case list** — each case is an input (a prompt, a user message, a document to summarize) paired with something you expect back.
2. **A runner** — a loop that feeds each input to the thing under test (a prompt template, a chain, an API call) and captures what comes out.
3. **A scorer** — a function that compares actual output to expected output and returns pass/fail (or a score).
4. **A report** — an aggregate: how many passed, which ones failed, and enough detail to go debug the failures.

That's the whole architecture. Notice what it deliberately does *not* have yet: no dataset curation strategy (that's lesson 3), no adversarial inputs (lesson 4), no similarity scoring or embeddings (lesson 5), no model-graded judging (lesson 6), no CI wiring (lesson 8). This lesson is about getting the loop itself running with the crudest possible scorer — exact match or a simple substring/keyword check — because the crude scorer is enough to prove the loop works and enough to catch real regressions on cases where the expected answer genuinely is fixed.

The "test file for model behavior" framing matters because it changes what a prompt change *is*. Without a harness, changing a prompt is an edit you eyeball and ship. With a harness, changing a prompt is an edit you run against the suite, and the suite either stays green or tells you exactly which cases broke. This is the same psychological shift that unit tests gave to conventional software: you stop being afraid to touch things, because you have a fast, cheap way to find out if you broke something.

A harness earns its keep the first time it catches something eyeballing would have missed — and it will, almost immediately, because human attention is bad at noticing "case 14 out of 20 now fails" when you're staring at case 20's nice-looking output.

```mermaid
flowchart TD
    A[Case list: input + expected] --> B[Runner: loop over cases]
    B --> C[Call the thing under test]
    C --> D[Scorer: compare actual vs expected]
    D --> E{Pass or fail?}
    E -->|Pass| F[Tally pass]
    E -->|Fail| G[Tally fail + log diff]
    F --> H[Report: pass rate + failure list]
    G --> H
```
**A harness is just a loop wrapped around a comparison, run over every case, tallied at the end.**

## The workflow (copy this)

Here is a minimal harness, deliberately using nothing more exotic than a list of dicts, a loop, and string comparison. The point is to show you can write this in under 20 minutes with no framework.

```python
# eval_harness.py
import json

# Step 1: the case list. Each case is one thing you're checking.
cases = [
    {
        "id": "greeting-english",
        "input": "Hello, how are you?",
        "expected_contains": "hello",  # loose check, case-insensitive
    },
    {
        "id": "refund-policy-lookup",
        "input": "What is your refund policy?",
        "expected_contains": "30 days",
    },
    {
        "id": "unsupported-request",
        "input": "Can you cancel my flight?",
        "expected_contains": "can't",  # should decline gracefully
    },
]

def call_model(input_text: str) -> str:
    # Step 2 (part of the runner): this is your actual pipeline —
    # a prompt template, an API call, a chain. Swap this out for
    # whatever you're testing. Kept as a stub here.
    from my_app import run_prompt
    return run_prompt(input_text)

def score(case: dict, actual: str) -> bool:
    # Step 3: the scorer. Crude on purpose — a substring check,
    # case-insensitive. This is the "exact-match-ish" end of the
    # spectrum covered properly in lesson 5.
    return case["expected_contains"].lower() in actual.lower()

def run_harness(cases: list) -> dict:
    results = []
    for case in cases:
        actual = call_model(case["input"])
        passed = score(case, actual)
        results.append({
            "id": case["id"],
            "passed": passed,
            "input": case["input"],
            "expected_contains": case["expected_contains"],
            "actual": actual,
        })

    passed_count = sum(1 for r in results if r["passed"])
    total = len(results)

    # Step 4: the report.
    print(f"\n{passed_count}/{total} passed\n")
    for r in results:
        status = "PASS" if r["passed"] else "FAIL"
        print(f"[{status}] {r['id']}")
        if not r["passed"]:
            print(f"       expected to contain: {r['expected_contains']!r}")
            print(f"       actual: {r['actual']!r}")

    return {"passed": passed_count, "total": total, "results": results}

if __name__ == "__main__":
    summary = run_harness(cases)
    # write full results to disk so you can diff runs later
    with open("eval_results.json", "w") as f:
        json.dump(summary, f, indent=2)
```

Run it: `python eval_harness.py`. You get a pass count and, for every failure, the input, what you expected, and what you actually got — the three things you need to start debugging.

A few concrete steps to go from "read this code" to "have your own harness":

1. **Write down 5-10 cases by hand first.** Don't build the runner before you have cases — you'll build the wrong shape. Pick cases where you already know the right answer because you wrote the feature to produce it.
2. **Pick the crudest scorer that isn't trivially wrong.** Substring match, exact match after lowercasing/trimming, a regex, a JSON key check. Resist reaching for an LLM judge or embeddings on day one — you don't need them yet and they hide bugs in your harness itself.
3. **Make the runner call your real pipeline**, not a mocked-out fragment. If your feature involves retrieval, formatting, post-processing — route all of it through the harness. An eval that skips the parts of the pipeline that actually break in production tells you nothing.
4. **Print failures with full context.** id, input, expected, actual. You will read this output constantly; make it legible now.
5. **Run it before and after every prompt change**, even trivial-looking wording tweaks. This is the entire payoff of the lesson — the habit, not the tooling.

## Produce the artifact

Take the harness above (or your own variant) and produce these two things before moving to the next lesson:

- **`eval_harness.py`** (or equivalent in your language) — runnable, with your own `call_model` wired to your actual feature, not a stub.
- **A case list of at least 5 real cases** you can currently answer correctly by eye, covering at least: one straightforward/typical input, one input the feature should refuse or decline, and one input near a known boundary of the feature's scope.

Run it once now. Note the pass count. That number is your baseline — the next time you touch the prompt, you'll run this again and compare. If you don't have a real feature to point it at yet, use a stand-in: a summarization prompt, a classification prompt, anything with a checkable output. The mechanics matter more than the domain at this stage.

## Pitfalls

- **Treating pass/fail as free of judgment calls.** Even "substring match" requires you to decide what substring is acceptable evidence of correctness. Don't let the harness's mechanical feel fool you into thinking the case design isn't also a design decision — it is, and a bad one produces a harness that's green for the wrong reasons.
- **Writing cases you already know will pass.** It's tempting to write a harness that flatters your prompt. A harness with a 100% pass rate the day you write it either means your feature is trivial or your cases are too easy — go add harder ones.
- **Forgetting non-determinism exists.** LLM outputs vary run to run even at low temperature. A single run through the harness can pass today and fail tomorrow on the exact same case with no code change. At this stage, just be aware of it — don't chase it yet; lesson 8 covers repeats and thresholds that tolerate this properly.
- **Building the scorer before the cases.** If you don't have cases yet, you don't know what shape of comparison you need. Cases first, always.
- **Conflating "runs without crashing" with "passes."** A harness that only checks the call didn't throw an exception isn't evaluating behavior — it's evaluating uptime. Make sure your scorer inspects content.
- **Letting the case list live only in your head or in a chat scrollback.** If it's not in a file you can run and re-run, it's not a harness — it's still vibes-testing with extra steps.

> **Common misconception:** "An eval harness needs an LLM judge or embeddings to be legitimate." It doesn't. A five-line substring check run consistently over ten written-down cases catches more regressions than zero automated checks ever will. Fancier scorers (covered in lessons 5 and 6) solve a different problem — grading open-ended, non-exact output — not the problem of "should I even bother measuring."

## Terms used

- **Case** — a single (input, expected-output-or-criterion) pair in your eval dataset.
- **Runner** — the code that loops over cases and calls the system under test on each one.
- **Scorer** — the function that compares actual output to the expectation and returns pass/fail or a numeric score.
- **Pass rate** — passed cases divided by total cases; the single number you track over time.
- **Regression** — a case that used to pass and now fails after a change.
- **Baseline** — the pass count/rate recorded before a change, used for comparison after the change.
- **System under test** — whatever you're evaluating: a raw prompt, a full RAG pipeline, an agent loop. The harness treats it as a black box that takes an input and returns an output.

## Going deeper

- The next lesson, "Building the Golden Set," is about *where the cases come from* — this lesson assumed you'd write a handful by hand, which is fine for getting started but doesn't scale and doesn't reflect real usage.
- "Adversarial and Edge Cases" extends the case list with inputs designed to break the feature on purpose, including permanent regression tests for every bug you've ever fixed.
- "Deterministic Metrics" formalizes the scorer step — this lesson used a substring check as a stand-in for a whole family of code-based scorers, each with a documented blind spot.
- If you want prior art on the general shape of "test suite for a probabilistic system," look at how any team doing offline evaluation of a search or ranking system talks about test sets and metrics — the pattern (fixed inputs, fixed expectations, automated scoring, tracked over time) long predates LLMs and isn't unique to them.

## Check yourself

1. What are the four parts of a minimal eval harness, and what does each one do?
2. Why is a substring-match scorer a reasonable starting point instead of an LLM judge?
3. What's wrong with a harness whose cases are all ones you're confident will pass?
4. Why does a harness need to call the *real* pipeline rather than a simplified stand-in?
5. Your harness goes from 9/10 passing to 8/10 passing after a one-word prompt tweak, and you didn't touch the failing case's topic at all. What should you do before assuming the tweak is safe to revert?

<details><summary>Answers</summary>

1. A case list (inputs + expectations), a runner (loops over cases and calls the system under test), a scorer (compares actual to expected and returns pass/fail or a score), and a report (aggregates results and surfaces failures with enough detail to debug).
2. It's fast, cheap, deterministic, and easy to debug when it's wrong. It proves the loop and case design work before you add the complexity and cost of a model-graded scorer, and it's genuinely sufficient for many cases where the expected answer is fixed and simple.
3. It tells you nothing — a 100% pass rate on trivially-passing cases isn't evidence the feature works, it's evidence you didn't test anything hard. You want cases that could plausibly fail.
4. Because bugs live in the parts you'd otherwise skip — retrieval, formatting, post-processing, prompt assembly. An eval that only tests a stubbed-out fragment can be green while the real feature is broken.
5. Investigate the newly-failing case directly: re-run it a few times to rule out non-determinism, and read the actual vs. expected output. A one-word tweak causing collateral failure on an unrelated case is exactly the kind of regression a harness exists to catch — don't dismiss it just because the topic seems unrelated.

</details>

## TL;DR

- A minimal eval harness has four parts: case list, runner, scorer, report.
- Start with a crude scorer (exact/substring match) over a handful of hand-written cases — don't reach for LLM judges or embeddings yet.
- The runner must call your real pipeline, not a simplified stub, or the eval is measuring the wrong thing.
- Every failure report should show input, expected, and actual — that's what you need to debug.
- Run the harness before and after every prompt change; the pass count before a change is your baseline.
- LLM outputs are non-deterministic — a single run can differ case to case, day to day; this lesson doesn't solve that yet, lesson 8 does.
- The payoff isn't the code, it's the habit: measure, don't eyeball, every time you touch the prompt.
