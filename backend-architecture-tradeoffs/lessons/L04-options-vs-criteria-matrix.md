# Comparing Options Against Criteria
> **Traceable over intuitive**: A decision matrix turns your criteria sheet into a head-to-head comparison where every score has a reason and every guess has a flag.

**Tier:** Novice  ·  **Lesson handle:** Build a decision matrix: options as columns, weighted criteria as rows, each cell scored with a one-line justification and a confidence flag, ending in a provisional pick and the single experiment that would most change the answer.

---

## Intuition

Imagine you are buying a used car. You have already done the work from L03: you know you need something reliable for a 45-minute highway commute, that you have $12,000 to spend, and that cargo space matters because you haul gear on weekends. You have your criteria written down with weights.

Now you walk onto the lot and the first car you see is a clean 2019 Honda Civic. It is priced right, it looks great, and your gut says yes. You pull out your phone and start researching — but you are only researching that Civic. You are trying to confirm a decision you have already made emotionally rather than compare it against anything.

This is the anchor trap, and it kills more architecture decisions than any technical mistake. The first option you seriously consider becomes the default. Everything else gets evaluated as a deviation from it rather than as a genuine alternative.

The decision matrix is the antidote. It forces you to generate real alternatives before you start scoring, then score all of them against the same criteria with the same rigor. The Civic might still win — but now it wins because it actually scored better, not because it walked onto the lot first.

In backend architecture, the anchor is almost always the thing someone already built or the thing someone read about last week. "We should use Kafka" arrives with the same confidence as "we should buy that Civic" and with the same absence of comparison. The decision matrix does not prevent Kafka from winning. It prevents Kafka from winning by default.

---

## What's actually happening

### The comparison problem

When you compare options informally, two failure modes dominate.

The first is **selective criteria application**: you unconsciously apply different criteria to different options. You ask "but can it scale?" about the boring option and never ask it about the exciting one. The matrix forces every option through every criterion.

The second is **confidence conflation**: you treat things you know for certain the same as things you are guessing. "PostgreSQL handles 10,000 writes/second at our schema complexity" might be a fact you measured. "Cassandra would handle it better" is almost certainly a guess. When both live in the same sentence, you cannot tell which beliefs are load-bearing. The confidence flag in the matrix separates facts from guesses and points you toward the experiments that matter.

### Weighted scoring

A decision matrix has three structural elements:

**Options** are the columns. Each is a genuine candidate, meaning something you could actually implement. You need at least three — the "do nothing / keep what you have" option, the simplest possible new option, and the option that maximizes the highest-weighted criterion. More than five and the matrix becomes a spreadsheet project rather than a decision tool.

**Criteria** are the rows. These come directly from your L03 criteria sheet — do not invent new criteria during scoring, because that is how you retroactively justify the option you already prefer. Each criterion carries a weight (1–5 or a percentage). Higher weight means a criterion can swing the outcome; lower weight means a criterion is a tiebreaker at best.

**Scores** are the cells. Each cell is a number (1–5 works well) plus a one-line justification plus a confidence flag (H / M / L — High, Medium, Low). The number without the justification is an opinion. The justification without the confidence flag pretends everything is equally known. You need all three.

The final row is a weighted sum: for each option, multiply each score by its criterion weight and add. This gives you a number to sort by. The number is not the decision — it is the structured opinion your current knowledge supports.

### The role of the spike

Wherever you wrote L (Low confidence) in a cell, you have identified a guess that could change the outcome. Rank those guesses by their potential impact: a low-confidence score on a weight-5 criterion is dangerous; a low-confidence score on a weight-1 criterion is fine to live with. The single highest-impact low-confidence cell is where your spike goes.

A spike is a small, timeboxed investigation — a proof of concept, a benchmark, a conversation with someone who has run the system in production — designed to convert a guess into a fact. One good spike before committing is worth more than a month of architecture discussion. You do not spike everything; you spike the one thing that would most change the answer.

### Timeboxing to avoid paralysis

A decision matrix is a tool, not a religion. The point is to make a traceable decision faster and with more confidence, not to achieve certainty before moving. Timebox the matrix exercise: for most backend decisions a staff engineer should be able to produce a draft matrix in two to four hours and a refined one (after any spikes) in one to two days. If you are still adding rows and columns after that, you are procrastinating with extra steps.

The provisional pick at the bottom of the matrix is explicitly provisional. It says: "Given what we know now, this option scores best. Here is the one experiment that would change the answer. If we run that experiment and the result holds, this becomes the committed pick."

---

## The workflow (copy this)

**Time budget:** 2–4 hours to draft, 1–2 days if a spike is needed.

**Step 1 — Bring your criteria sheet.**
Do not start until L03 is done. You need criteria that are already weighted and measurable. If you are tempted to run this lesson without L03, you will invent criteria on the fly to justify the option you prefer. Do the prior work.

**Step 2 — Generate at least three options before evaluating any.**
Write them all down before you score a single one. Required candidates:
- Option A: "Do nothing / keep what we have." This is almost always a legitimate option and it is almost always omitted because it feels defeatist. It is not. It is the baseline every other option must beat.
- Option B: The simplest thing that could possibly work. One database, one server, no new infrastructure. Boring on purpose.
- Option C+: Options that maximize one or more of your highest-weighted criteria, even if they introduce complexity.

Cap at five options. If you have more than five serious candidates, do a quick pass to eliminate options that fail a hard constraint (from L03) before building the matrix.

**Step 3 — Build the skeleton.**
Create a table. Options are column headers. Criteria (with weights) are row labels. Leave cells empty for now. Add a "Weighted Total" row at the bottom.

**Step 4 — Score each cell independently.**
For each (option, criterion) pair:
1. Write a score from 1 to 5 (5 = excellent fit, 1 = poor fit).
2. Write a one-line justification. This forces you to have a reason. If you cannot write one, your score is a guess — mark it L.
3. Write a confidence flag: H (you measured it or have direct production experience), M (you have strong indirect evidence — benchmarks, credible case studies, architectural reasoning), L (you are extrapolating or guessing).

Do not let one person fill in the whole matrix alone. Disagreements on scores or confidence levels are signal — they mean two people have different models of reality, and you want to surface that before committing.

**Step 5 — Compute the weighted totals.**
For each option: sum of (score × weight) across all criteria. Write the totals in the final row.

**Step 6 — Identify the highest-impact low-confidence cell.**
Look at every L cell. For each, compute (weight × score) to estimate its potential impact on the total. The L cell with the highest impact is your spike target. Write it down explicitly: "The single experiment that would most change this answer is ___."

**Step 7 — Write the provisional pick.**
State which option has the highest weighted total and why. Note the caveats — which criteria it scores poorly on, which L cells could flip it. If the spike is cheap (a few hours), run it and return to Step 4 with the result. If the spike is expensive, the provisional pick becomes the committed pick with a logged assumption.

**Step 8 — Hand the matrix to a skeptic.**
Ask them to find the one score they would change and why. If they change it, update the cell and recompute. If the outcome flips, your decision was sitting on a single assumption — that is important to know before committing.

---

## Produce the artifact

Below is a worked example. The scenario: a team is choosing a job queue for an internal background processing service. The service processes image thumbnails on upload. Current volume is 200 jobs/day; projected 18-month volume is 50,000/day. The team is three engineers, all comfortable with Python and PostgreSQL. No dedicated ops person.

**Criteria (from L03 criteria sheet):**

| # | Criterion | Weight | Hard constraint? |
|---|-----------|--------|-----------------|
| C1 | Operational simplicity (no new infra to run) | 5 | No |
| C2 | Throughput ceiling at 50k jobs/day | 4 | Yes — must reach 50k/day |
| C3 | At-least-once delivery guarantee | 4 | Yes — must not silently drop |
| C4 | Visibility into queue depth and failures | 3 | No |
| C5 | Cost at projected scale | 2 | No |
| C6 | Local dev parity (run same system locally) | 2 | No |

**Options:**

| | Option A: Keep current (cron + DB polling) | Option B: PostgreSQL-backed queue (pgqueue / Celery+PG) | Option C: Redis + Celery | Option D: AWS SQS |
|---|---|---|---|---|
| **C1** (w=5) | 5 — nothing to add; "H" | 4 — one new library, same DB; "H" | 2 — Redis is new infra to operate; "H" | 4 — managed, no infra to run; "H" |
| **C2** (w=4) | 2 — DB polling at 50k/day will cause lock contention; measured at 5k/day already shows lag; "H" | 4 — PG queues handle 50k/day comfortably with SKIP LOCKED; "H" | 5 — Redis throughput is not the bottleneck; "H" | 5 — SQS throughput is effectively unlimited for this load; "H" |
| **C3** (w=4) | 3 — cron can miss jobs on crash between poll and mark-done; "H" | 5 — transactional enqueue + SKIP LOCKED = strong at-least-once; "H" | 3 — depends on Celery acks config; easy to misconfigure; "M" | 5 — SQS visibility timeout + DLQ = solid at-least-once; "H" |
| **C4** (w=3) | 1 — no dashboarding; manual SQL queries; "H" | 3 — need to build or adopt Flower/custom; "M" | 4 — Flower gives good visibility out of box; "H" | 3 — CloudWatch metrics are available but basic; "H" |
| **C5** (w=2) | 1 — cost is zero but hidden: DB load is growing; "M" | 5 — no added cost; "H" | 3 — Redis instance ~$30–80/mo at this scale; "H" | 3 — SQS ~$0.40/million requests; at 50k/day ≈ 1.5M/mo ≈ $0.60/mo, negligible; "H" |
| **C6** (w=2) | 5 — runs locally trivially; "H" | 5 — same DB as local dev; "H" | 3 — need Redis in docker-compose; "H" | 1 — localstack possible but adds friction; "M" |
| **Weighted Total** | **(5×2)+(4×2)+(4×3)+(3×1)+(2×1)+(2×5) = 10+8+12+3+2+10 = 45** | **(5×4)+(4×4)+(4×5)+(3×3)+(2×5)+(2×5) = 20+16+20+9+10+10 = 85** | **(5×2)+(4×5)+(4×3)+(3×4)+(2×3)+(2×3) = 10+20+12+12+6+6 = 66** | **(5×4)+(4×5)+(4×5)+(3×3)+(2×3)+(2×1) = 20+20+20+9+6+2 = 77** |

> Note: weighted total = sum of (score × weight) per row.

**Hard constraint check:**
- C2 (throughput): Option A fails — score 2 with "H" confidence and a hard constraint. Option A is eliminated.
- C3 (delivery): All remaining options have scores ≥ 3. Option C has an M-confidence score of 3 — flag for review.

**Highest-impact low-confidence cell:**
Option C / C3: confidence M, score 3, weight 4 — potential swing of up to 8 weighted points if Celery acks are actually misconfigured in our standard setup. Option D / C6: confidence M, score 1, weight 2 — potential swing of 4 points; smaller impact.

**Spike target:** "Set up Celery with Redis locally, send 100 jobs, kill the worker mid-job, and confirm jobs are re-queued with our default config. Time budget: 2 hours."

**Provisional pick:** Option B (PostgreSQL-backed queue), weighted total 85.

Rationale: highest score by a significant margin (85 vs 77 for SQS, 66 for Redis). Wins on operational simplicity — the highest-weighted criterion — because it requires no new infrastructure. Strong delivery guarantee. Only gap is queue visibility (C4 = 3), which can be addressed with a lightweight dashboard after launch.

The spike on Option C / C3 could improve C's score, but even a perfect score there (20+20+20+12+6+6 = 84) would not beat Option B. Option B's lead is robust to the main uncertainty.

---

**Decision matrix template (blank):**

```
Scenario: [what you are deciding]
Date: [date]
Participants: [who scored this]

CRITERIA
| #  | Criterion              | Weight (1–5) | Hard constraint? |
|----|------------------------|--------------|-----------------|
| C1 |                        |              |                 |
| C2 |                        |              |                 |
| C3 |                        |              |                 |
| C4 |                        |              |                 |

OPTIONS
| Criterion (weight) | Option A: [name] | Option B: [name] | Option C: [name] |
|--------------------|------------------|------------------|------------------|
| C1 (w= )           | score / reason / confidence | ... | ... |
| C2 (w= )           | ... | ... | ... |
| C3 (w= )           | ... | ... | ... |
| C4 (w= )           | ... | ... | ... |
| **Weighted Total** | | | |

HARD CONSTRAINT CHECK
[ ] All options pass all hard constraints, or failing options are eliminated.

HIGHEST-IMPACT LOW-CONFIDENCE CELL
Option ___, Criterion ___, weight ___, score ___, confidence L.
Spike: [what you would do, time budget].

PROVISIONAL PICK
Option ___, weighted total ___.
Rationale: [2–3 sentences].
This pick changes if: [the spike result or assumption that would flip it].
```

---

## Pitfalls

### Pitfall 1: Building the matrix around a decision you have already made

**Symptom:** Your preferred option scores 5 on every high-weight criterion. The criteria weights conveniently match the preferred option's strengths. No cell is marked L because you wrote the scores with confidence that was borrowed from your conclusion.

**Fix:** Generate the options list before you look at the criteria weights. Score every option before you compute any totals. Ask someone who was not in the room to pick the highest-score option from your matrix before telling them which one you were expecting to win.

### Pitfall 2: Omitting "do nothing"

**Symptom:** The matrix compares three new architectures but never asks whether the current system, with minor fixes, is good enough.

**Fix:** Always include the current state as an explicit option with an explicit score. Sometimes it wins. When it does not, the matrix shows concretely why the migration is worth its cost — which you will need when you explain the decision to the team.

### Pitfall 3: Inventing criteria during scoring to defend a score

**Symptom:** You are filling in the matrix and you notice Option B scores poorly on something you care about, so you add a new criterion row to capture it.

**Fix:** Criteria are frozen before scoring starts. They come from L03. If you discover a criterion you genuinely missed, stop, add it to the criteria sheet with an explicit weight and rationale, then score all options on it — not just the one that prompted it. Never add a criterion that only affects one option.

### Pitfall 4: Treating all low-confidence scores as equally risky

**Symptom:** You have six L cells, you note them all as "things to verify someday," and the spike never happens.

**Fix:** Compute the impact of each L cell explicitly: (weight × potential score swing). Only the top one or two matter before committing. The others are acceptable uncertainty — log them as assumptions in the ADR (coming in L05) and move.

### Pitfall 5: Analysis paralysis — the matrix expands forever

**Symptom:** You keep adding options, refining criteria, splitting scores, requesting more data. Two weeks in, nothing has been decided.

**Fix:** The timebox is not optional. Two to four hours for a draft. One to two days if a spike is required. If you cannot make a provisional pick within that budget, the problem is not the matrix — the problem is that you are using the matrix to avoid a decision you are afraid of. Name that fear out loud; it is usually faster to address it directly than to research it away.

### Pitfall 6: Scoring options in the wrong order

**Symptom:** You score your preferred option first, then use it as a reference point for all other scores. Every other option is "slightly worse" or "slightly better" on each dimension, anchored to the first score you wrote.

**Fix:** Score all options on one criterion at a time, not one option across all criteria. Go row by row, not column by column. This forces you to compare apples to apples for each dimension before moving to the next.

### Pitfall 7: Ignoring the hard constraints as an elimination pass

**Symptom:** An option fails a hard constraint (a must-have from L03) but still ends up in the final comparison because it has a high weighted total.

**Fix:** Run the hard constraint check as a pre-filter before you compute totals. Any option that fails a hard constraint — regardless of its score — is eliminated. A system that cannot meet a must-have is not a candidate, no matter how well it scores on nice-to-haves.

---

## Terms used

- **Decision matrix**: A structured table where options are columns, weighted criteria are rows, each cell contains a score and justification, and the final row is a weighted total — making the comparison traceable rather than intuitive.

- **Anchor trap**: The cognitive bias where the first option seriously considered becomes the default; all subsequent options are evaluated as deviations from it rather than as independent candidates.

- **Confidence flag**: A label attached to each cell score indicating how well-evidenced the score is: H (measured or direct experience), M (strong indirect evidence), L (extrapolation or guess). Separates facts from guesses.

- **Spike**: A small, timeboxed investigation — proof of concept, benchmark, or expert conversation — designed to convert a specific low-confidence guess into a high-confidence fact before committing.

- **Weighted total**: The sum of (score × criterion weight) across all criteria for a given option. The number is not the decision; it is the structured opinion your current knowledge supports.

- **Provisional pick**: The option with the highest weighted total at the end of the matrix exercise, held explicitly as provisional until the highest-impact spike result is known.

- **Hard constraint elimination**: The pre-filter step that removes any option failing a must-have criterion before weighted totals are computed.

- **Row-by-row scoring**: Scoring all options on one criterion before moving to the next, to prevent anchoring one option's scores to another's.

- **Criteria freeze**: The rule that no new criteria may be added after scoring begins, to prevent retroactive justification of a preferred option.

---

## Going deeper

**Practice drill:** Take a decision your team made in the last six months — any architectural choice — and reconstruct the matrix retroactively. What were the real options? What were the actual criteria and weights? Where would the low-confidence cells have been? Does the matrix support the decision that was made, or does it surface an assumption that was never tested? Retroactive matrices are surprisingly revealing.

**Read next:** [L05 — One-Way Doors, Blast Radius, and the Decision Record](./L05-reversibility-blast-radius-adr.md). The matrix tells you what to pick. L05 tells you how seriously to treat the choice: calibrating the depth of your analysis against how reversible the decision is, and capturing the reasoning in a format your future team can interrogate. The ADR is how the matrix becomes institutional memory rather than a document no one can find.
