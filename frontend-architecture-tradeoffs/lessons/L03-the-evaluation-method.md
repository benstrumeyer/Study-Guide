# L03 — The Evaluation Method: Comparing Options, Not Vibes

> **The spine of the guide**: A disciplined, evidence-driven loop for comparing competing options against weighted criteria — so every decision domain that follows has a repeatable method underneath it.

**Tier:** Novice  ·  **Lesson handle:** Run a full option comparison for one real decision end to end — options table scored against rung-2 criteria, a named riskiest assumption, and a spike plan to test it.

---

## Intuition

Imagine you are buying a car. You have a budget, three passengers every day, and you drive 40 miles of highway. A friend recommends a two-seat sports car because he loves his. Another friend recommends whatever he bought last year. You test-drive the sports car and it feels great.

None of that is a decision process. That is vibes with a steering wheel.

A real decision process looks like this: you write down what you actually need — cargo volume, fuel economy, rear seats, budget ceiling — and you weight those criteria by how much each one matters. Then you list every option that could plausibly work, including renting, including doing nothing. Then you score each option against each criterion, using evidence where you have it and marking your assumptions where you do not. You find the cell in the matrix where your evidence is thinnest and you go gather evidence there before committing.

Architecture decisions work exactly the same way. The "car that feels great on the test drive" is React because you used it last job. The "friend's recommendation" is whatever framework got a good conference talk. The method in this lesson replaces vibes with a loop you can run on any decision domain in this guide — rendering strategy, state management, styling, system boundaries — and reach a choice you can explain and defend six months later when reality has changed.

The loop has five steps:

1. Enumerate viable options (including "do nothing" and "buy something off the shelf").
2. Score each option against the weighted criteria you extracted in L02.
3. Name your riskiest assumption — the cell in the matrix you scored from thin air.
4. Design a spike to test that assumption before you commit.
5. Write a one-paragraph rationale that captures what you chose, what you rejected, why, and what would make you revisit.

That is the whole method. The rest of this lesson is about how to do each step well and how to avoid the ways it goes wrong.

---

## What's Actually Happening

### The cognitive trap you are escaping

Human brains are bad at comparing options against multiple criteria simultaneously. We anchor on the first option we encounter, we over-weight the criteria we can easily quantify, and we confuse familiarity with fitness. The psychological term is "availability heuristic" combined with "confirmation bias": we reach for the tool we know and then find evidence that confirms the reach was correct.

In frontend work this manifests as:

- "We use Next.js because everyone uses Next.js" — availability heuristic.
- "We evaluated Redux and it has 22,000 GitHub stars" — quantifying the wrong criterion.
- "We built a prototype in Framework X and it felt clean" — anchoring on the prototype's aesthetics rather than its fit against criteria.

The evaluation method does not eliminate bias. It surfaces bias explicitly enough that you can catch it.

### The decision matrix as a forcing function

A decision matrix is a table where rows are options and columns are criteria. Each cell holds a score — typically 1–5 — and the final column is a weighted sum. The matrix is not magic. Its value is not the number it produces. Its value is that it forces you to:

- Be explicit about what you are optimizing for (the columns).
- Be explicit about what the evidence is for each score (the cell annotations).
- Notice which cells you filled in quickly because you knew the answer and which cells you filled in slowly because you were guessing.

The cells you filled in by guessing are your assumptions. Assumptions are not bad — you cannot fully evaluate anything without them. But unexamined assumptions are dangerous. Making them visible is the whole point.

### Spikes as evidence-gathering machines

A spike is a time-boxed experiment designed to answer exactly one question. It is not a prototype. It is not a proof of concept for the whole system. It answers one specific falsifiable question: "Does this option satisfy criterion X at the performance level we need?" The output of a spike is a yes/no answer plus the evidence that supports it.

Spikes are valuable because they convert assumptions into facts before the cost of being wrong gets paid in production. A two-day spike that proves your riskiest assumption wrong is worth weeks of rework later.

### Second-order effects and the option you did not model

Every option comparison has a ghost option: the second-order consequence that none of the options make explicit. When you choose a rendering strategy, you are also choosing a deployment topology, a caching model, and a team skill requirement. When you choose a state management library, you are also choosing a data-fetching pattern and a testing approach.

A rigorous evaluation names these second-order effects as additional criteria rows in the matrix, or at minimum calls them out as risks in the rationale. If you skip this, you will optimize perfectly for the stated criteria and get surprised by the unstated ones.

### What "do nothing" and "buy" really mean

Every option comparison should include two options that teams habitually skip:

**"Do nothing"** means: what happens if we leave the current decision in place? For a greenfield project this is "ship with no state management library and use prop drilling and local state." For a migration project this is "keep the existing approach and pay its ongoing cost." Doing nothing has a cost. Name it explicitly so you are comparing real alternatives, not "our chosen option" against a vacuum.

**"Buy it off the shelf"** means: is there a library, a hosted service, or an abstraction that solves this problem so we do not have to? Teams that skip this option consistently build undifferentiated infrastructure. The question "should we build this or buy it" deserves a cell in the matrix, not a casual dismissal.

---

## The Workflow (copy this)

Run this loop for every architecture decision that scores "expensive to undo" from L01. For cheap reversible decisions, skip to step 5 and write a one-line rationale.

---

**Step 1: List your weighted criteria**

Pull these from your L02 work. You should have 4–8 criteria with explicit weights (e.g., 1–5 where 5 = must-have, 1 = nice-to-have). If you do not have these yet, stop and do L02 first. An evaluation without criteria is just a popularity contest.

Example criteria for a rendering strategy decision:

| Criterion | Weight (1–5) | Measurement |
|---|---|---|
| Time-to-first-byte on product pages | 5 | Lighthouse / WebPageTest on prod-like infra |
| SEO: pages indexable without JS | 5 | Google Search Console crawl report |
| Developer velocity: new page type takes | 3 | Hours to build + hours to test |
| Operational cost at 100k req/day | 3 | Vercel/Cloudflare pricing calculator |
| Team skill match | 4 | Self-assessment against tech stack |

---

**Step 2: Enumerate options, including do nothing and buy**

Write down every option that could plausibly satisfy the top two or three criteria. Do not pre-filter by familiarity. You are looking for genuine alternatives. For a rendering decision, the options might be:

1. Full client-side rendering (Vite + React, no SSR)
2. Server-side rendering on every request (Next.js / Remix)
3. Static site generation with incremental static regeneration (Next.js ISR)
4. Static generation + client hydration for dynamic sections (Astro islands)
5. Edge-rendered HTML (Cloudflare Workers + a thin framework)
6. Do nothing: keep the current Rails monolith serving HTML and sprinkle React only where needed

Each option is a real candidate until the matrix eliminates it.

---

**Step 3: Fill the matrix — score evidence quality as you go**

Build the table. For each cell, score 1–5 how well the option satisfies the criterion. But immediately next to the score, write one of three evidence tags:

- **[K]** — Known. You have a benchmark, a measurement, or direct production experience.
- **[I]** — Inferred. You have indirect evidence: a case study, a framework's documented behavior, a teammate's credible past experience.
- **[A]** — Assumed. You have no real evidence. This is your gut.

Example fragment (rendering strategy, two criteria):

| Option | TTFB (w=5) | SEO Indexable (w=5) |
|---|---|---|
| CSR only | 2 [K] — measured 1.8s on 3G | 1 [K] — Google confirmed deferred indexing |
| SSR on request | 5 [I] — Next.js docs + Vercel case studies | 5 [K] — trivially true |
| ISR | 4 [I] — Vercel case study matches our scale | 5 [K] — trivially true |
| Astro islands | 4 [A] — never deployed at this scale | 5 [K] — trivially true |
| Edge-rendered | 5 [A] — theoretical sub-50ms globally | 5 [K] — trivially true |
| Rails + sprinkles | 4 [K] — current prod measurement | 4 [I] — crawl report mostly clean |

The column of evidence tags is more valuable than the scores. It tells you where your confidence lives.

---

**Step 4: Compute weighted scores, then pause**

Multiply each score by its weight and sum the row. This gives you a ranked list. Do not ship that list directly.

Instead, read the [A] tags. Every assumed score in a high-weight criterion cell is a risk. Write them out:

> "We scored Edge-rendered 5/5 on TTFB based on theoretical latency numbers. We have never run this stack. If that score is actually a 3/5 in our specific deployment context, the ranking changes materially."

That sentence is the thing you must test before you commit.

---

**Step 5: Name the riskiest assumption and design a spike**

Pick the single [A] tag in the highest-weight column that, if wrong, would change which option wins. That is your riskiest assumption. Write it as a falsifiable claim:

> **Riskiest assumption:** Edge-rendered HTML from Cloudflare Workers will produce a TTFB under 100ms for 95% of requests to our product catalog, given our database and API latency profile.

Now design a spike to test it. A spike plan has four parts:

1. **Question:** What specific, measurable thing will you learn?
2. **Method:** What will you build or run?
3. **Time-box:** How long will you spend? (Typical range: 4 hours to 2 days. More than 2 days is a prototype, not a spike.)
4. **Pass/fail criterion:** What answer makes you confident in your score?

Example spike plan:

> **Question:** Can our product catalog endpoint deliver sub-100ms TTFB from the edge 95% of the time?
>
> **Method:** Build a single Workers function that proxies our existing product API, caches at the edge for 60s, and renders a static HTML shell. Deploy to Cloudflare. Run WebPageTest from 5 global locations with 10 runs each.
>
> **Time-box:** 1 day.
>
> **Pass/fail:** Median TTFB under 100ms from US East, US West, EU West. If any region exceeds 200ms median, assumption fails.

If the spike passes, update your [A] to [K] and confirm the ranking. If it fails, update the score, re-rank, and proceed with the now-more-honest matrix.

---

**Step 6: Reason about second-order effects**

Before you commit to the winning option, spend 20 minutes on this question for each option in your top two:

> "If we choose this option, what else does that commit us to that is not in the matrix?"

Write these down. Common second-order effects in frontend decisions:

- Rendering strategy choice → deployment platform constraints, cold-start latency for serverless, CDN cache invalidation model.
- State management choice → testing strategy, code-splitting granularity, data-fetching pattern compatibility.
- Styling choice → design token format, Storybook setup, bundle size on critical path.

You are not trying to enumerate every downstream consequence. You are looking for consequences that are (a) expensive to undo and (b) not reflected in your current criteria. If you find one, add it as a criterion to the matrix and re-score.

---

**Step 7: Write the rationale**

The rationale is a single paragraph — four to six sentences — that captures:

1. What option you chose.
2. What the top one or two competing options were and why they lost.
3. What your riskiest assumption was and how the spike resolved it.
4. What conditions would make you revisit this choice.

This paragraph becomes the first paragraph of your Architecture Decision Record (covered in L04). Write it now, before the decision is stale.

Example:

> We chose ISR on Next.js deployed to Vercel. The main competitor was edge-rendered HTML on Cloudflare Workers, which scored higher on theoretical TTFB but failed our spike: our product API adds 180ms of latency that cannot be hidden at the edge without a caching layer we have not built. ISR's 4/5 TTFB score is confirmed by our Vercel pilot deployment measuring 320ms median TTFB on US East, against the 600ms+ we measured on our current CSR setup. We would revisit this if our catalog grows beyond 50,000 SKUs (ISR rebuild time becomes a problem) or if we build an edge-compatible API cache (which would change the Workers spike result).

That is a rationale. Notice what it is not: it is not a list of the technology's features. It is not a defense of the framework. It is a record of the decision process, the evidence, and the conditions for change.

---

## Produce the Artifact

Below is a blank template. Fill it in for one real decision you are facing or have recently made. The rendering strategy decision is the worked example in this lesson, but you can substitute any decision from L01 that scored "expensive to undo."

---

### Option Comparison: [Decision Name]

**Date:** \_\_\_\_\_\_\_\_\_\_  
**Decider(s):** \_\_\_\_\_\_\_\_\_\_  
**Context (one sentence):** \_\_\_\_\_\_\_\_\_\_

---

#### Weighted Criteria (from L02)

| # | Criterion | Weight (1–5) | How to Measure |
|---|---|---|---|
| C1 | | | |
| C2 | | | |
| C3 | | | |
| C4 | | | |
| C5 | | | |

---

#### Options

1. \_\_\_\_\_\_\_\_\_\_
2. \_\_\_\_\_\_\_\_\_\_
3. \_\_\_\_\_\_\_\_\_\_
4. Do nothing (keep current approach)
5. Buy / use existing tool \_\_\_\_\_\_\_\_\_\_

---

#### Decision Matrix

| Option | C1 (w=\_) | C2 (w=\_) | C3 (w=\_) | C4 (w=\_) | C5 (w=\_) | Weighted Total |
|---|---|---|---|---|---|---|
| Option 1 | score [tag] | | | | | |
| Option 2 | score [tag] | | | | | |
| Option 3 | score [tag] | | | | | |
| Do nothing | score [tag] | | | | | |
| Buy | score [tag] | | | | | |

Evidence tags: **[K]** = Known, **[I]** = Inferred, **[A]** = Assumed

---

#### Riskiest Assumption

> "We scored [option] [score] on [criterion] based on [what]. If the real score is [lower], then [other option] wins instead."

---

#### Spike Plan

| | |
|---|---|
| **Question** | |
| **Method** | |
| **Time-box** | |
| **Pass/fail criterion** | |

---

#### Second-Order Effects

| If we choose... | We are also committing to... | Already in matrix? |
|---|---|---|
| Option 1 | | Y / N |
| Option 2 | | Y / N |

---

#### Rationale (4–6 sentences)

> We chose \_\_\_\_. The main competitor was \_\_\_\_ which lost because \_\_\_\_. Our riskiest assumption was \_\_\_\_ and the spike [confirmed / rejected] it by \_\_\_\_. We would revisit this choice if \_\_\_\_.

---

## Pitfalls

### Pitfall 1: False precision — the matrix produces a number so you trust it

The weighted total at the end of the matrix is not a ground truth. It is a summary of your assumptions and evidence quality. A matrix where every high-weight cell is tagged [A] is not a decision; it is a structured list of things you need to find out.

**Fix:** After computing the weighted total, count the [A] tags on criteria with weight 4 or 5. If there are more than two, you do not have enough evidence to commit. Design spikes first.

---

### Pitfall 2: Criteria gaming — you pick the winner first, then design criteria to justify it

This is the most common failure mode. You know you want to use the framework your team knows. So you add a "team familiarity" criterion and weight it 5/5. Suddenly your preferred option wins.

This is not always wrong — team familiarity is a legitimate criterion. But it is wrong when you add it after looking at the scores, specifically to shift the outcome.

**Fix:** Write down your criteria and weights before you fill in any scores. Then fill in the scores. Do not adjust weights after seeing the scores unless you can articulate a criterion-level reason (not an outcome-level one) for the change.

---

### Pitfall 3: Missing "do nothing" — the current approach is invisible

Teams consistently fail to put the current approach in the matrix. This means they are comparing new options against each other rather than against the status quo. The current approach has known costs and known benefits. Omitting it makes the comparison dishonest.

**Fix:** The "do nothing" row is mandatory. Score it as honestly as you score the alternatives.

---

### Pitfall 4: The spike scope creeps into a prototype

A spike is one question, one day (maximum two). If your spike requires building a complete feature, you have either scoped it wrong or chosen the wrong assumption to test. A spike that takes a week is just delaying the decision under the label of "doing research."

**Fix:** Write the spike's pass/fail criterion before you start building. If you cannot state a binary outcome, you have not scoped it tightly enough. The spike ends when you can answer yes or no to the question.

---

### Pitfall 5: The rationale is written after the decision was already implemented

A rationale written retrospectively is not a rationale; it is a justification. The context, the alternatives, the riskiest assumption — all of these are most accurately captured at the moment of decision, not three months later when the option you did not choose has been forgotten.

**Fix:** Write the rationale before you start implementation. The skeleton in the "Produce the Artifact" section should be filled in before a single line of production code is written.

---

### Pitfall 6: Second-order effects are not criteria, so they are ignored

The decision matrix only captures what you put in it. If your rendering strategy choice implies a specific deployment platform choice, and that platform choice has significant cost or lock-in implications, those implications belong in the matrix — or at minimum in the rationale as named risks.

**Fix:** After filling in the matrix, spend fifteen minutes explicitly asking "what else does this option commit us to?" for each of the top two options. If you find something expensive, add it to the matrix. If you find something small, put it in the rationale.

---

### Pitfall 7: Using the method for cheap reversible decisions

The evaluation loop is overhead. Running it on "should we use Tailwind's `cn()` utility or a custom `classnames` wrapper" is waste.

**Fix:** Gate this method on reversibility. If the decision scores "easy to undo" from L01, make the call in ten minutes, write a one-line rationale, and move on. Reserve the full loop for decisions that are expensive to reverse or have wide blast radius.

---

## Terms Used

- **Decision matrix** — A table where rows are options and columns are criteria; cells hold scores; the final column holds a weighted sum of scores. Used to make tradeoffs explicit and comparable across multiple criteria simultaneously.

- **Weighted criteria** — Criteria with an assigned importance score (typically 1–5) that allows different criteria to exert proportional influence on the final score. Higher weight means the criterion matters more to the outcome.

- **Evidence tag** — A label on a cell in the decision matrix indicating the quality of evidence behind the score: [K] Known (measured), [I] Inferred (indirect evidence), [A] Assumed (no evidence).

- **Spike** — A time-boxed experiment designed to answer exactly one falsifiable question. Output is a yes/no answer plus the evidence that produced it. Not a prototype; not a proof of concept for the whole system.

- **Riskiest assumption** — The [A]-tagged cell in the highest-weight column whose score, if wrong, would change which option wins the matrix. The spike is designed to test this assumption before commitment.

- **Second-order effect** — A consequence of choosing an option that is not captured by the stated criteria — a downstream commitment, constraint, or cost that the option choice implies.

- **Rationale** — A 4–6 sentence record of what was chosen, what was rejected and why, what the riskiest assumption was and how it was resolved, and what conditions would make the decision worth revisiting.

- **"Do nothing"** — The option of leaving the current approach in place. Always included in the matrix as an explicit row so its costs and benefits are honestly compared to the alternatives.

- **Falsifiable claim** — A statement that can be proven wrong by a concrete experiment. "Sub-100ms TTFB on 95% of requests" is falsifiable. "Good performance" is not.

- **False precision** — The error of treating the weighted total from a decision matrix as a reliable measurement when the underlying scores are mostly assumptions. The number looks precise; the confidence behind it is not.

- **Criteria gaming** — The error of choosing criteria or weights after seeing the scores, specifically to make a predetermined preferred option win the matrix.

---

## Going Deeper

**Practice this rung by running the full loop on a decision you have already made.** Take a technology choice from the last six months — a framework, a library, a data layer. Reconstruct the matrix as best you can. Find the cells you would have tagged [A]. Ask: did you run a spike? If not, did the assumption turn out to be correct?

Doing this retrospectively is uncomfortable and instructive. The goal is to calibrate how often your assumptions were wrong and in which direction, so your future spike planning is better targeted.

**Read next:**

- "Architecture Decision Records: A Practical Guide" — Michael Nygard's original blog post on ADRs, and the GitHub repo `joelparkerhenderson/architecture-decision-record` for templates.
- Marty Cagan's *Inspired* has a chapter on discovery spikes that translates directly to this method even though it is framed as product work.
- The "option value" concept from real-options theory explains formally why preserving reversibility has economic value — useful background for the next rung.

**Bridge to L04:** You now know how to run a decision comparison and write a rationale. L04 takes that rationale and turns it into a durable record — one that captures not just what you chose but the context, the constraints, and the signals that should trigger a revisit. It also introduces the reversibility lens formally: how much rigor a decision deserves depends on how expensive it is to undo, and the decision record is where you name that cost explicitly.
