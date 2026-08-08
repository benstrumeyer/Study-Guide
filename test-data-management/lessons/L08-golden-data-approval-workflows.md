# L08 — Golden Data and Approval Workflows

## Intuition

A print shop keeps a signed-off proof pinned to the wall. Every run off the press gets held up next to that proof. If a color is off, if the bleed shifted a millimeter, the run stops — not because anyone wrote a rule like "cyan must be between 0x1a and 0x1c," but because a human already looked at the proof once, decided "this is right," and everything after that is judged against it. Nobody re-derives correctness from first principles on every run. They compare against the reference.

Golden data is that pinned proof for software. For a huge class of outputs — a rendered invoice, a generated report, a serialized API payload, a compiler's emitted assembly, a diff of a database migration — writing a precise assertion is either impossible (the output is too large and structured) or so weak it stops meaning anything ("assert response is not None"). So instead of asserting properties, you capture one known-good output, put it in version control next to the test, and every future run diffs the fresh output against that stored copy byte-for-byte or field-for-field. Match: pass. Mismatch: stop and show a human the diff.

That second half is the part people skip, and it's the part that makes this lesson its own topic instead of a subsection of L01. A golden file is only as trustworthy as the discipline around updating it. The moment "the test failed" becomes "just run the regenerate script and commit," the golden file stops being a reference proof and starts being a mirror — it now says "whatever the code did today," which is a test that can never fail no matter what breaks. Golden data and the approval workflow that governs it are a single unit. One without the other is either a brittle nuisance (golden data, no review process — churns on every incidental change) or a rubber stamp (frictionless regeneration — never catches anything real).

## What's actually happening

**Golden file / golden data.** A stored artifact — a text file, a JSON blob, an image, a rendered page — that represents the accepted, correct output of some unit of behavior for a specific input. It's checked into the repo alongside the test that uses it, usually in a `__golden__/`, `testdata/`, or `__snapshots__/` directory.

**Snapshot testing.** The mechanical technique: run the code, serialize its output to a comparable form, and diff that against the stored golden file. This term comes out of the frontend world (Jest made it famous for React component trees) but the technique is language- and domain-agnostic — Go's standard library convention (`testdata/` + a `-update` flag), Rust's `insta` crate, .NET's `Verify`, Python's `syrupy` or `pytest-golden` are all the same idea wearing different clothes.

**Approval testing.** A specific, stricter flavor of snapshot testing that treats every mismatch as a literal approval request rather than a pass/fail. On mismatch, the tool writes the new output to a `*.received.*` file next to the existing `*.approved.*` file and fails the test. A human opens a diff tool, looks at exactly what changed, and — only if it's correct — overwrites the `.approved` file with the `.received` one. The name comes from tools in the ApprovalTests family (originally Java/.NET, ported widely), but the pattern — separate "received" and "approved" files, explicit promotion step — is worth adopting even if you don't use that literal library, because it's the mechanism that keeps a human in the loop by construction instead of by policy.

**Why this is a different tool than a hand-written assertion**, not just a lazier version of one:

| | Hand-written assertion | Golden/snapshot test |
|---|---|---|
| Authoring cost | High — you enumerate every field you care about | Low — capture the whole output once |
| Coverage | Narrow, precise — only what you thought to check | Broad, shallow — catches anything that changed, including things you didn't think to check |
| Failure message | Specific ("total was 41.00, expected 40.00") | A diff — sometimes noisy, sometimes exactly what you need |
| Best for | Small number of semantically important invariants (totals reconcile, status transitions are legal) | Large, structured, or rendered outputs where "what could go wrong" is an open set (templates, serializers, generated docs, compiler output) |
| Failure mode when neglected | Silently under-covers — a bug ships because nobody wrote the assertion for it | Silently over-approves — a bug ships because someone accepted the diff without reading it |

They're complementary, not competitors. A receipt-rendering test might snapshot the whole rendered text *and* keep one hand-written assertion that `total == sum(line_items)`, because that invariant is important enough to be enforced even if a careless approval slips through.

**Why goldens rot.** Two forces work against a golden file staying meaningful:

1. **Frictionless regeneration.** If "update the golden" is a single flag (`--update-snapshots`) that a developer runs locally and commits without reading the diff, the golden becomes tautological. It now encodes "whatever main branch currently emits," not "what we decided was correct."
2. **Nondeterminism baked into the output.** Timestamps, UUIDs, random ordering of a dict/set, floating-point last-digit jitter, locale-dependent number formatting — any of these inside the captured output makes the test flaky. Flaky tests train people to stop reading diffs and just re-approve, which is the same failure as #1 by a different door. The fix is **normalization before comparison**: scrub or freeze anything nondeterministic (inject a fixed clock, seed the RNG, sort collections, round floats to a fixed precision) so the only thing that can differ between runs is the thing you actually intend to test.

**When golden testing is the wrong tool.** If the thing you're testing has a small, well-understood set of properties that must always hold (a sort function's output is ordered, a parser round-trips, an amount never goes negative), a property-based test or a targeted assertion is a better fit than a golden file — golden data answers "does this match what we saw before," not "does this satisfy the rule that actually matters," and it can pass while quietly violating an invariant nobody thought to snapshot-check separately (see the total-reconciliation example under Produce the artifact). Reach for golden/snapshot testing specifically when the output is large, structured or rendered, and hard to characterize with a short list of properties — templates, generated documents, serialized payloads, compiler/formatter output, CLI help text.

Binary formats (images, PDFs, compiled artifacts) are a third complication: git can store the diff but a human reviewing a PR can't read it, so the "review the diff" step of the workflow needs a format-aware differ (perceptual image diff, PDF-to-text extraction before comparing) or it silently degrades into "trust the CI green checkmark," which is exactly the rubber-stamp failure mode this lesson is about avoiding.

## The workflow

1. **Capture the baseline deliberately.** Run the code once against a known input. Don't just accept whatever comes out — read it, line by line, the way you'd review a PR. This is the one point in the whole lifecycle where a human is verifying correctness from first principles; every later run only checks *sameness*, not correctness. If you skip this step, you've enshrined a bug as the permanent expected output.
2. **Normalize before you freeze.** Strip or fix anything nondeterministic (timestamps, IDs, ordering) so the golden file is stable across runs and machines. Do this before you commit the first golden, not after the first flaky failure.
3. **Commit the golden file next to the test**, in a directory name that signals "generated reference data, reviewed on change" (`__golden__/`, `testdata/`, `__snapshots__/`) so reviewers know the rules are different from regular source files.
4. **Every subsequent run compares, never overwrites, by default.** The test binary/CI runner should have no ambient way to rewrite golden files during a normal `test` invocation — regeneration is a separate, explicitly-invoked mode (`UPDATE_GOLDEN=1 pytest`, `go test -update`, `jest -u`), and that mode must never run automatically in CI.
5. **On an intentional output change**, the developer runs the update mode locally, then — critically — reviews the diff between old and new golden themselves before staging it, the same way they'd review their own code diff. The updated golden file is committed as part of the same PR as the code change that caused it.
6. **A second human reviews the golden diff as part of code review**, not as a rubber-stamped side effect of "tests pass." The PR description should say *why* the output changed. Some teams enforce this with a CODEOWNERS entry on the golden directory, or a CI check that flags "this PR touches `__golden__/` — confirm the diff was reviewed" as a required checklist item rather than silently allowing it.
```mermaid
stateDiagram-v2
    [*] --> NoGolden
    NoGolden --> Approved: capture baseline,<br/>human reviews line by line
    Approved --> Comparing: test runs
    Comparing --> Approved: output matches
    Comparing --> PendingReview: output differs
    PendingReview --> Approved: human approves diff,<br/>promotes received to approved
    PendingReview --> Comparing: human rejects diff,<br/>fixes the code instead
```
*A golden file is in exactly one state at a time — the workflow's whole job is making sure only a human moves it out of PendingReview.*

7. **Audit periodically for drift.** A golden file that hasn't been touched in a year while the code path around it has changed six times is a red flag in either direction — either the behavior genuinely hasn't changed (fine) or the test has stopped being exercised/normalized correctly and is quietly passing on autopilot (not fine). A lightweight scheduled job comparing `git log -1 --format=%ct <golden-file>` against the last-modified time of the source files in the same feature directory surfaces this without much machinery — flag any pair where the source has moved on by, say, 90+ days more recently than its golden.

| Signal | Likely meaning | Action |
|---|---|---|
| Golden unchanged, source unchanged | Healthy — nothing to do | none |
| Golden unchanged, source changed repeatedly | Test may not be exercising the changed path, or behavior genuinely stable | Manually re-run and diff by hand to confirm it's still meaningful |
| Golden changed every PR that touches the file | Golden is too broad/noisy, or output has real nondeterminism leaking through | Narrow the golden's scope or fix normalization |
| Golden changed, no PR description mentioning why | Review discipline gap | Add/enforce a PR checklist item |

## Produce the artifact

The behavior: a billing service renders a plain-text receipt for an order. This is exactly the kind of output where hand-written assertions are weak (`"total" in text` tells you almost nothing about formatting, spacing, or line-item correctness) but a full-text snapshot catches everything, including things nobody thought to assert.

**`receipt.py`** — the behavior under test:

```python
from dataclasses import dataclass

@dataclass
class LineItem:
    sku: str
    description: str
    qty: int
    unit_price_cents: int

def render_receipt(order_id: str, items: list[LineItem]) -> str:
    lines = [f"Receipt #{order_id}", "-" * 32]
    total_cents = 0
    for item in items:
        line_total = item.qty * item.unit_price_cents
        total_cents += line_total
        lines.append(
            f"{item.description:<20} x{item.qty:<2} "
            f"${line_total / 100:,.2f}"
        )
    lines.append("-" * 32)
    lines.append(f"{'TOTAL':<20}    ${total_cents / 100:,.2f}")
    return "\n".join(lines)
```

**`tests/test_receipt_golden.py`** — a small hand-rolled harness (in real code you'd likely reach for `syrupy` or `pytest-golden`, but writing it out once makes the mechanics visible):

```python
import os
import difflib
from pathlib import Path

from receipt import render_receipt, LineItem

GOLDEN_DIR = Path(__file__).parent / "__golden__"

def assert_matches_golden(name: str, actual: str):
    golden_path = GOLDEN_DIR / name
    if os.environ.get("UPDATE_GOLDEN") == "1":
        golden_path.write_text(actual, encoding="utf-8")
        return

    if not golden_path.exists():
        raise AssertionError(
            f"No golden file at {golden_path}. "
            f"Run with UPDATE_GOLDEN=1 to create it, then review it before committing."
        )

    expected = golden_path.read_text(encoding="utf-8")
    if actual != expected:
        diff = "\n".join(difflib.unified_diff(
            expected.splitlines(), actual.splitlines(),
            fromfile="approved (golden)", tofile="received (actual)", lineterm=""
        ))
        raise AssertionError(
            f"Output for '{name}' does not match golden file.\n{diff}\n\n"
            f"If this change is intentional, run:\n"
            f"  UPDATE_GOLDEN=1 pytest tests/test_receipt_golden.py\n"
            f"then review the diff in {golden_path} before committing it."
        )

def test_receipt_basic():
    items = [
        LineItem("SKU-1", "Wireless Mouse", 2, 1999),
        LineItem("SKU-2", "USB-C Cable", 3, 899),
    ]
    actual = render_receipt("A-1001", items)
    assert_matches_golden("receipt_basic.txt", actual)
```

**`tests/__golden__/receipt_basic.txt`** — captured once, reviewed, committed:

```
Receipt #A-1001
--------------------------------
Wireless Mouse       x2  $39.98
USB-C Cable          x3  $26.97
--------------------------------
TOTAL                   $66.95
```

**The re-approval workflow, documented in `tests/__golden__/README.md`** so it isn't tribal knowledge:

```markdown
# Golden files in this directory

These files are the accepted, reviewed output of the receipt renderer.
Tests compare fresh output against them; they do not get regenerated by CI.

## Updating a golden file
1. Run: UPDATE_GOLDEN=1 pytest tests/test_receipt_golden.py
2. Run: git diff tests/__golden__/ and READ the diff. Every line matters —
   this is the same as reviewing a code change.
3. If the diff shows exactly the change you intended and nothing else,
   stage it and mention the golden-file change explicitly in the PR
   description ("updates receipt_basic.txt because line-item spacing
   changed from L14").
4. A second reviewer must look at the golden diff during code review,
   same as any other file in the PR — do not approve on green CI alone.

## What CI does
CI runs `pytest` with UPDATE_GOLDEN unset. It can only fail on mismatch,
never regenerate. If CI is red because of a golden mismatch, that is the
signal to do steps 1-4 locally, not to add UPDATE_GOLDEN to the CI job.
```

**The CI gate that keeps step 4 honest** — the workflow only works if CI is structurally incapable of self-approving. A GitHub Actions job for this repo:

```yaml
# .github/workflows/test.yml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install -r requirements.txt
      # Deliberately NOT setting UPDATE_GOLDEN here — a mismatch must fail
      # the build, never silently rewrite the golden file mid-pipeline.
      - run: pytest tests/
      - name: Fail if golden files were modified during the test run
        run: git diff --exit-code tests/__golden__/
```

That last step is a belt-and-suspenders check: even if some future change accidentally wires `UPDATE_GOLDEN` into the CI environment, `git diff --exit-code` catches the mutation and fails the build before it can merge.

**The regression this harness would have caught.** Suppose a later refactor "cleans up" the formatting code and changes the total line from a comma-grouped `f"${total_cents / 100:,.2f}"` to a naive `f"${total_cents / 100}"`:

```python
lines.append(f"{'TOTAL':<20}    ${total_cents / 100}")
```

For this order the output silently becomes `TOTAL                   $66.95000000000002` — a floating-point artifact leaking into a customer-facing receipt. No hand-written assertion like `"TOTAL" in text` would ever notice; it's still true. The golden diff catches it immediately:

```
- TOTAL                   $66.95
+ TOTAL                   $66.95000000000002
```

That one-line diff is the entire value proposition of this technique: a formatting/precision regression in generated output, invisible to narrow assertions, visible instantly to a full-output comparison.

**A note on the received/approved variant.** The harness above uses the "update flag rewrites the golden in place" style (Go/Jest/syrupy convention) — simple, but it means the previous golden is gone the instant you regenerate, and your only record of "what changed" is `git diff`. The stricter approval-testing style keeps both files on disk simultaneously instead of relying on git to reconstruct the before/after:

```
tests/__golden__/receipt_basic.approved.txt   # last accepted output
tests/__golden__/receipt_basic.received.txt   # freshly produced output, only exists on mismatch
```

A failing test writes `.received.txt` without touching `.approved.txt`, so both are sitting on disk side by side for a human (or a diff tool, or an IDE plugin) to compare before anyone decides to promote `.received` to `.approved` (typically `mv` or a helper script) and delete the `.received` file. The two approaches encode the same workflow; the received/approved pair just makes the "there is an unreviewed candidate sitting here" state a literal file on disk instead of an implicit `git status`, which is why teams doing frequent golden updates often prefer it — the pending-review state is impossible to miss.

## Pitfalls

- **Rubber-stamp regeneration.** Running the update flag and committing without reading the diff. This is the single most common way golden tests die — they keep passing, they just stop meaning anything. The fix is procedural (documented workflow, second reviewer on golden diffs), not technical.
- **Nondeterminism baked into the golden.** Timestamps, UUIDs, unsorted map/dict iteration, floating-point jitter, locale-dependent formatting. Any of these makes the test flaky, and flaky tests train people to re-approve without reading — the same outcome as the rubber-stamp problem, arrived at through fatigue instead of laziness. Normalize (fixed clock, seeded RNG, sorted output) before you ever capture the first golden.
- **Goldens too large or too holistic.** A single golden file capturing an entire 800-line rendered HTML page means a one-field change produces a diff nobody can read carefully, so reviewers skim instead of reading. Scope golden files to one behavior at a time; prefer several small, targeted goldens over one giant one.
- **Binary golden formats.** Images, PDFs, compiled binaries can be diffed by git but not read by a human in a PR review. Without a format-aware differ (perceptual image diff, text extraction from PDF before comparing), the review step degrades into "CI is green, ship it" — approval in name only.
- **No CI gate against silent updates.** If a pre-commit hook or a CI job is allowed to run with the update flag set, the human approval step is bypassed structurally, not just by bad habit. The update mode must be something a developer invokes deliberately and locally.
- **Golden tests as a substitute for all testing.** Over-reliance means logic bugs that happen to "look right" in the rendered output — a total that's coincidentally correct despite a wrong calculation — hide inside a passing snapshot. Keep a small number of hard invariant assertions (totals reconcile, status transitions are legal) alongside the snapshot, not instead of it.
- **Golden files that encode incidental detail instead of the actual contract.** If the golden captures internal field ordering, debug metadata, or an object's full `repr()` instead of the customer-visible surface, every incidental refactor breaks tests that shouldn't care, and the team learns to regenerate reflexively — right back to rubber-stamping. Serialize only what the contract actually promises.
- **Merge conflicts on shared golden files.** Large, frequently-touched golden fixtures conflict often in git when two branches both regenerate them. Keep goldens small and scoped per-behavior (as in this lesson's artifact) rather than one shared mega-fixture, and give directories clear ownership.
- **Unstable inputs feeding a golden test.** If the input to the behavior under test is itself built with, say, a factory that generates random values on every run (see [L02 Factories, Builders, and a Shared Test-Data Toolkit](./L02-factories-builders-shared-toolkit.md)), the golden comparison becomes meaningless before normalization even enters the picture — the output legitimately differs every run because the *input* differs. Golden tests need fixed, literal, checked-in inputs, not randomly generated ones; save randomized generation for property-based tests where varying input is the point.

## Terms used

- **Golden file / golden data** — a stored, version-controlled artifact representing the accepted-correct output of a specific behavior for a specific input.
- **Snapshot testing** — the general technique of comparing fresh output against a previously captured, stored copy.
- **Approval testing** — a stricter snapshot discipline using separate "received" (fresh, unreviewed) and "approved" (accepted) files, with an explicit human promotion step between them.
- **Fixture drift** — the gap that opens up between what a golden file says and what the system actually should produce, usually from either neglect (stale golden, code moved on) or rubber-stamping (golden moved on, nobody checked it was still correct).
- **Re-approval workflow** — the documented, procedural discipline (who updates, who reviews, what CI is and isn't allowed to do) that keeps golden-file updates meaningful instead of automatic.
- **Received / approved pair** — the two-file convention (`*.received.*`, `*.approved.*`) used by approval-testing tools to make the promotion step explicit and diffable.
- **Rubber-stamp regeneration** (informal term used in this lesson) — updating a golden file via automation and committing it without a human reading the diff, which silently converts the test from "checks correctness" to "checks nothing."
- **Normalization / masking** — scrubbing or freezing nondeterministic parts of an output (timestamps, IDs, ordering, floating-point precision) before capturing or comparing it, so the diff only reflects intentional change.
- **Structural diff vs. textual diff** — comparing parsed structure (e.g., JSON tree, ignoring key order) versus comparing raw text/bytes; structural diffing avoids noise from irrelevant formatting/ordering differences that textual diffing would flag.

## Going deeper

- Sibling lessons: [L01 Test Data as a Controlled Variable](./L01-test-data-as-a-controlled-variable.md) frames why data-caused failures are a distinct category golden tests are built to catch; [L02 Factories, Builders, and a Shared Test-Data Toolkit](./L02-factories-builders-shared-toolkit.md) is what NOT to use for the *inputs* to a golden test (see Pitfalls); [L05 Seeding Known-Good Baselines](./L05-seeding-known-good-baselines.md) is the adjacent-but-different discipline of seeding *inputs* deterministically (golden data is about *expected outputs*, seeding is about *starting state* — they often pair in the same test); [L07 PII-Safe Synthetic Data](./L07-pii-safe-synthetic-data.md) matters if a golden file is ever captured from a real production example — it needs the same anonymization pass before it's committed to a repo; [L09 Test Data Across Environments](./L09-test-data-across-environments.md) covers keeping goldens reproducible across local/CI/demo so a golden captured on a developer's machine doesn't drift from what CI produces.
- Existing corpus: `../writing-good-tests/_index.md` for the general taxonomy of assertion styles this technique sits inside; `../testing-strategy/_index.md` for where golden/snapshot tests belong in a test pyramid (usually a thin layer wrapping otherwise-hard-to-assert-on output, not a replacement for unit tests); `../integration-e2e-testing/_index.md` since golden files are common at integration boundaries (API contracts, rendered templates); `../testing-in-ci/_index.md` for enforcing the "CI never regenerates" rule as an actual pipeline gate; `../design-docs-adrs/_index.md` for writing the re-approval workflow itself as a short ADR so it survives team turnover instead of living only in one person's head; `../quality-assurance/_index.md` for the broader review-discipline framing this lesson borrows from (a golden-file approval is a lightweight, automatable form of the same "someone signs off on the artifact" idea).
- Worth knowing by name even if you don't use them directly: Jest snapshot testing (`toMatchSnapshot`), ApprovalTests and Verify (.NET/Java, the received/approved-pair originators), `syrupy` and `pytest-golden` (Python), Go's `testdata/` + `-update` convention (standard library idiom, no external dependency needed), `insta` (Rust). They all implement the same workflow in this lesson with different file layouts and flag names — once you've built the harness by hand once, the "real" tools are just ergonomics on top of it.
