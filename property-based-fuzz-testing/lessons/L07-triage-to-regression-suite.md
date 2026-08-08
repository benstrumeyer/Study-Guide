# L07 — Triaging Failures Into a Permanent Regression Suite

## Intuition

A fuzzer or a property-based test is a dog that digs up dead animals in your yard. That's its job, and it's good at it — [[L06-coverage-guided-fuzzing]] taught it to dig faster and smarter, [[L03-reading-the-shrink]] taught it to bring you the whole carcass instead of a scattered trail of bones. But if you don't bury the thing properly, the dog digs the same hole again next week. It re-finds the same bug, in the same code path, from a slightly different random seed, and someone on your team spends another afternoon "discovering" a bug that was already discovered and fixed six months ago — except this time nobody remembers that, so it gets re-triaged, re-explained in a new ticket, and possibly re-fixed with a different, inconsistent approach.

The fix for that isn't a smarter dog. It's a morgue: a permanent, checked-in, always-running regression suite where every failure the fuzzer or the property engine has ever found gets logged, minimized, and frozen as a literal, human-readable test case forever. This is the least glamorous lesson in this guide and the one that determines whether your generative testing program compounds in value over years or just generates a pile of one-off GitHub issues that get closed and forgotten.

Three ideas anchor this lesson, and they're easy to conflate if you haven't been burned by them:

1. **Triage** — deciding whether a new failure is actually new, or a duplicate of something you already know about, wearing a different disguise (different random bytes, same root cause).
2. **Minimization** — reducing whatever the fuzzer handed you (a 40KB crash file, a 300-element random list) down to the smallest input that still reproduces the failure, so a human can actually read the regression test in a year.
3. **Regression corpus** — the permanent, versioned home where minimized, triaged failures live as fixed test cases that run on every commit, forever, regardless of whether the fuzzer or property engine ever runs again.

None of this replaces the property test or the fuzz harness that found the bug in the first place — [[L01-why-examples-miss-bugs]] and [[L06-coverage-guided-fuzzing]] still run continuously, hunting for the *next* bug. The regression suite is additive: it's your guarantee that the bugs you already paid to find never come back for free.

## What's actually happening

When a property-based test or a coverage-guided fuzzer finds a failure, it hands you one of two shapes of evidence, and they need different handling:

**Property-based counterexample.** The framework (Hypothesis, fast-check, QuickCheck, jqwik) generated random structured data, found an input that broke your `assert`, and then *shrunk* it — see [[L03-reading-the-shrink]] — down to a small, semantically minimal counterexample. You typically get this as a normal stack trace with the offending value printed inline. It's already close to minimal. The open question is *reproducibility*: where does that exact value live after the test run ends?

**Coverage-guided fuzzer crash.** The fuzzer (libFuzzer, AFL++, go test -fuzz, Atheris) mutated raw bytes against a binary target and found an input that crashed it, hung it, or tripped a sanitizer. You get a crash artifact file (raw bytes, often ugly and non-minimal — libFuzzer corpus entries can be kilobytes) plus a stack trace or sanitizer report. The bytes are *not* minimal — mutation doesn't optimize for readability — and the open question is both *minimization* and *deduplication*, because a single root cause can produce hundreds of superficially different crash files.

Both shapes eventually need to answer the same four questions before they're allowed into the permanent suite:

| Question | Property-based answer | Coverage-guided fuzzer answer |
|---|---|---|
| Is it new or a duplicate? | Compare shrunk value's failure mode against known cases | Normalize the stack trace to a dedup hash, compare against a crash ledger |
| Is it minimal? | Usually yes, shrinker did it | No — run an explicit minimizer pass |
| Is it real, or an oracle bug? | Check: did the *property* assert something untrue, or did the code violate a true invariant? | Check: is the sanitizer flagging a real bug, or a benign pattern (e.g., intentional signed overflow with wraparound semantics)? |
| Will it reproduce identically on every future run, on every machine? | Only if you extract a literal, not a replay-by-seed | Only if the raw bytes are committed to the repo, not left in a local `crash-*` file |

That last row is where most teams quietly lose the value of their fuzzing investment. Hypothesis, for example, caches failing examples in a local `.hypothesis/examples/` SQLite database — which is almost always gitignored. It genuinely will replay that example on your machine tomorrow. It will not replay it on a teammate's machine, or in CI after a cache eviction, or after anyone runs `hypothesis database` cleanup. That cache is a convenience, not a source of truth. The source of truth is a literal value checked into a `.py`/`.ts`/`.go` file, or (Go's native fuzzing does this automatically) a byte-for-byte corpus file under version control. **Seed reproducibility means the reproduction lives in git, not in a local cache directory or an ephemeral CI artifact.**

```mermaid
flowchart TD
    A["New failure captured<br/>(shrunk value or crash artifact)"] --> B["Fingerprint it<br/>(dedup hash or invariant key)"]
    B --> C{"Fingerprint already<br/>in the crash ledger?"}
    C -->|"Yes, fixed"| D["Confirm regression test<br/>still passes, stop"]
    C -->|"Yes, still open"| E["Add as evidence,<br/>don't re-triage from scratch"]
    C -->|"No, unknown"| F["Minimize if not<br/>already minimal"]
    F --> G{"Root cause?"}
    G -->|"Real bug, in scope"| H["Fix the code"]
    G -->|"Oracle bug"| I["Fix the property<br/>or reference, not the code"]
    G -->|"Outside trust boundary"| J["File as won't-fix guard"]
    H --> K["Freeze as permanent<br/>regression test"]
    I --> K
    J --> K
    K --> L["Feed input back into<br/>seed corpus, log in ledger"]
```
*The triage decision path from a new failure to a permanent, ledger-logged regression test.*

## The workflow

1. **Capture** the failure completely before doing anything else. For a property test, that's the shrunk value plus the assertion that failed. For a fuzzer, that's the crash artifact file plus the full stack trace / sanitizer report, saved somewhere durable — don't let it live only in a CI log that rotates out in 30 days.
2. **Fingerprint** it. Compute a dedup key: normalize the stack trace (strip memory addresses, ASLR-randomized offsets, and line-noise; keep function names and frame order for the top 5-8 frames) and hash it. Property-based failures fingerprint on `(test function name, assertion/invariant violated)` rather than a stack, since the "stack" is usually just the assert line.
3. **Check the ledger.** Before opening a new investigation, look up the fingerprint against your crash ledger (a simple table — see below). If it's a known, already-fixed root cause, this is a duplicate: confirm the regression test that should be catching it is actually present and passing, and stop — no new triage needed.
4. **Minimize**, if the engine didn't already do it for you. Property-based shrinkers do this automatically. Raw fuzzer crash files usually need an explicit pass: `afl-tmin`, libFuzzer's `-minimize_crash=1`, or Go's built-in fuzz minimization (`go test -fuzz=FuzzName` automatically minimizes on crash before writing to `testdata/fuzz/`). Never skip this — an unminimized 6KB crash blob embedded as a test literal is unreadable and untrustworthy six months later; nobody will know which three bytes in it actually matter.
5. **Root-cause it.** Is this a real bug in the system under test, a bug in the *oracle* (the property itself, or the differential reference — see [[L04-property-patterns-playbook]]), or a known, accepted limitation that needs an explicit guard rather than a fix? Not everything a fuzzer finds is worth fixing — a fuzzer that feeds 4GB of zero bytes to a function that will only ever see request bodies capped at 1MB in production has found a theoretical OOM, not necessarily a P0.
6. **Fix** the underlying code (or the oracle, or add the guard).
7. **Freeze** the minimized, triaged input as a permanent, literal regression test, with a comment tracing it back to its origin (which harness found it, what the root cause was, what commit fixed it).
8. **Feed it back** into the seed corpus so future fuzzing runs mutate outward from a spot that has historically been fruitful — this is different from the regression test; the seed corpus grows the fuzzer's starting population, the regression suite locks in specific past failures as always-run assertions.
9. **Log it** in the crash ledger so step 3 works for the next person.
10. **Periodically prune.** If five regression cases all trace to the same root cause and the same fix, keep the one that's clearest and delete the redundant four — a bloated regression suite that takes 20 minutes to run stops getting run.

A minimal crash ledger is enough — a markdown table or a CSV, not a database:

| dedup-hash | first found | harness | root cause | status | regression test |
|---|---|---|---|---|---|
| `a1f9c2` | 2026-03-11 | property: `test_roundtrip_encode_decode` | signed 16-bit length field overflows at 32768 bytes | fixed (a1b2c3d) | `test_regression_length_field_overflow_at_32768_bytes` |
| `4f21e9` | 2026-04-02 | fuzz: `fuzz_frame_decode` | truncated frame reads past buffer end | fixed (d4e5f6a) | `test_regression_truncated_frame_raises_frame_error_not_indexerror` |
| `9c0a17` | 2026-04-02 | fuzz: `fuzz_frame_decode` | zero-checksum frame hangs resync loop | fixed (d9911ff) | `test_regression_all_zero_frame_does_not_hang_resync` |

## Produce the artifact

Below is a permanent regression file for a small binary `frame_codec` module (encode/decode with a length-prefixed, checksummed frame), replaying five previously-found failures — two from the property-based round-trip suite, three from a coverage-guided fuzz harness — as fixed pytest cases. Each case cites where it came from and why, so the "why does this weird test exist" question never has to be re-asked.

```python
"""
tests/test_frame_codec_regressions.py

Permanent regression suite for frame_codec.py.

Every case here was, at some point, a *live* finding from either the
Hypothesis property suite (test_frame_codec_properties.py, see L01/L03)
or the libFuzzer/Atheris harness (fuzz/fuzz_frame_decode.py, see L06).
Each is frozen as a minimized literal with a citation back to its origin
and root cause. Do not delete a case without checking CRASH_LEDGER.md —
its dedup hash is tracked there, and deleting the test does not delete
the risk of the fuzzer re-finding it next week.
"""

import pytest

from frame_codec import decode, encode, FrameError


# --- Case 1 -------------------------------------------------------------
# Origin: property test `test_roundtrip_encode_decode`, shrunk by
# Hypothesis from a random 340-byte payload down to this single case.
# Root cause: the length field was written as a signed 16-bit int; a
# payload of exactly 32768 bytes wraps to -32768, so decode() read a
# negative length and raised OverflowError instead of round-tripping.
# Fixed in commit a1b2c3d (length field switched to unsigned 32-bit).
def test_regression_length_field_overflow_at_32768_bytes():
    payload = b"\x00" * 32768
    assert decode(encode(payload)) == payload


# --- Case 2 -------------------------------------------------------------
# Origin: libFuzzer crash artifact crash-4f21e9... (fuzz/fuzz_frame_decode.py)
# Root cause: a truncated frame (header present, body chopped off) caused
# decode() to slice past the end of the buffer, raising IndexError
# instead of the documented FrameError contract. Fixed in commit d4e5f6a.
def test_regression_truncated_frame_raises_frame_error_not_indexerror():
    truncated = encode(b"hello world")[:4]  # header only, body missing
    with pytest.raises(FrameError):
        decode(truncated)


# --- Case 3 -------------------------------------------------------------
# Origin: libFuzzer crash artifact crash-9c0a17..., minimized from a 6KB
# corpus entry down to 6 bytes with `afl-tmin`.
# Root cause: an all-zero frame satisfied the checksum check by
# coincidence (0 == checksum(b"")), and the resync loop treated a
# zero checksum as "not a frame yet, keep scanning" — which never
# terminated on an input that was nothing but zeros. Fixed in commit
# d9911ff (resync loop is now bounded by remaining buffer length).
def test_regression_all_zero_frame_does_not_hang_resync():
    zero_frame = bytes(6)
    with pytest.raises(FrameError):
        decode(zero_frame)


# --- Case 4 -------------------------------------------------------------
# Origin: property test `test_roundtrip_encode_decode`, shrunk from a
# random unicode payload down to a single combining character.
# Root cause: encode() normalized text to NFC before writing bytes, but
# decode() never normalized on the way out, so round-trip equality
# failed for any string containing a combining character. Fixed in
# commit 22f9b0c (decode() now normalizes to match encode()'s contract).
def test_regression_combining_character_roundtrip():
    payload = "é".encode("utf-8")  # "e" + combining acute accent
    assert decode(encode(payload)) == payload


# --- Case 5 -------------------------------------------------------------
# Origin: libFuzzer crash artifact crash-11a08e... — an OOM, not a logic
# exception, caught by the ASAN allocator limit.
# Root cause: decode() trusted the declared length field and eagerly
# allocated a buffer of that size *before* checking how many bytes were
# actually available, so a crafted 6-byte header claiming a 4GB payload
# triggered a 4GB allocation. Fixed in commit 7bb214e (length is now
# bounds-checked against len(buf) before any allocation).
def test_regression_declared_length_bounded_by_actual_buffer_size():
    header = encode(b"x")[:2] + (0xFFFFFFFF).to_bytes(4, "big")
    with pytest.raises(FrameError):
        decode(header)
```

And the runbook that governs how the *next* failure earns a place in that file:

```markdown
# CRASH_TRIAGE_RUNBOOK.md

## When the property suite or fuzz harness reports a new failure

1. Capture the full repro before touching code: the shrunk value (property
   test) or the crash artifact + stack/sanitizer report (fuzzer). Save it
   outside of CI's log retention window — copy the artifact file into
   `fuzz/findings/<date>-<short-hash>/` and commit it, even before triage.

2. Fingerprint it:
   - Fuzzer crash: normalize the stack trace (strip addresses/offsets,
     keep function names for the top ~6 frames), hash it.
   - Property counterexample: use (test function name, invariant/assert
     that failed) as the key.

3. Look up the fingerprint in CRASH_LEDGER.md.
   - Known + already fixed -> this is a duplicate. Confirm the existing
     regression test still covers it and is passing. Stop here.
   - Known + still open -> add this occurrence as evidence, don't
     re-triage from scratch.
   - Unknown -> continue.

4. Minimize if the engine didn't already:
   - libFuzzer: rerun the target with `-minimize_crash=1`.
   - AFL++: `afl-tmin -i crash-file -o min-crash-file -- ./target`.
   - Go native fuzzing: automatic on crash, written to
     `testdata/fuzz/FuzzXxx/<hash>`.
   - Hypothesis/fast-check: shrinking is automatic; if the shrunk value
     still looks non-minimal, check for a bad `@composite`/generator
     that's over-constraining the shrink (see L02).

5. Root-cause and classify severity:
   - Real bug, in-scope for realistic inputs -> fix now.
   - Real bug, only reachable with inputs outside the trust boundary
     (e.g. input sizes the system will never see in production) ->
     file as a guard/hardening task, not a blocking bug.
   - Oracle bug (the property or differential reference was wrong) ->
     fix the test, not the code. Document why in the commit message so
     it doesn't get "re-fixed" against the code later.
   - Flaky/nondeterministic reproduction -> do not quarantine silently.
     Nondeterminism in a fuzz target is very often a real concurrency
     bug (see concurrency guide) wearing a "flaky test" disguise.

6. Fix the root cause (code or oracle).

7. Freeze: add the minimized input as a literal regression test in the
   relevant `test_*_regressions.py` file, with a comment citing origin,
   root cause, and fix commit. Confirm it fails against the pre-fix
   code (revert locally, run the new test, confirm red) before trusting
   it as evidence the bug is actually caught.

8. Feed the minimized input back into the seed corpus
   (`fuzz/corpus/<target>/`) so future fuzzing runs mutate outward from
   this neighborhood instead of rediscovering it from scratch.

9. Update CRASH_LEDGER.md: dedup hash, date found, harness, root cause,
   fix commit, regression test name, status.

10. Monthly: scan the ledger for clusters of entries with the same root
    cause and the same fix commit. Keep the clearest regression test,
    delete the redundant ones — a suite that takes too long to run stops
    getting run.
```

## Pitfalls

- **Corpus rot.** Fuzzer crash artifacts and seed corpora live in a directory that's gitignored or only cached in CI, not committed. The cache gets evicted, the finding evaporates, and the fuzzer "discovers" the exact same crash again next quarter — full price, no discount for having paid for it once already.
- **Deduping by raw bytes instead of root cause.** Forty different byte strings all trigger the same null-pointer-style bug through forty different mutation paths. Without stack-signature dedup, your regression suite balloons with forty near-identical tests, all provably testing the same one-line fix, and the suite's runtime grows without adding coverage.
- **Freezing a replay-by-seed instead of a literal value.** "Reproduce this by setting `HYPOTHESIS_SEED=12345`" is not reproducibility — it's a bet that the shrinking algorithm, the generator definitions, and the library version never change. They will. Extract the literal counterexample and hard-code it.
- **Skipping minimization before freezing.** A 4KB fuzzer blob embedded as a test literal is unreadable and untrustworthy. Nobody six months from now will know which 3 bytes in it are load-bearing and which are mutation noise; the test becomes something people are afraid to touch or delete.
- **Treating the regression test as a replacement for the property/fuzz target.** Deleting or narrowing the original property test once you have a frozen regression case throws away future-proofing — the property test explores *forever*, the regression test locks in *one specific past failure*. Keep both; they answer different questions.
- **Not testing the test.** "I added a regression test" is not evidence the bug is caught. Revert the fix locally and confirm the new regression test actually goes red first. A regression test that passes against both the buggy and the fixed code is worthless and will hide the next regression.
- **Flat severity triage.** Every crash treated as equally urgent means a fuzzer-found OOM from feeding 2GB of zero bytes into a function that only ever sees 1KB request bodies in production blocks a release the same way a real, reachable data-corruption bug would. Calibrate severity to the actual trust boundary (see threat-modeling/owasp-top-10 for how to reason about that boundary).
- **Silently quarantining flaky fuzz-found failures.** Marking a fuzzer's crash as `@flaky` / `@skip` without root-causing the nondeterminism is one of the most common ways a real concurrency bug (see concurrency guide) survives in production for years, because "flaky" became the permanent explanation instead of a temporary placeholder for "haven't triaged yet."
- **Forgetting to feed minimized inputs back to the seed corpus.** The regression suite catches the bug you already found; the seed corpus is what helps the fuzzer explore *past* that neighborhood into new code paths next time it runs (see [[L06-coverage-guided-fuzzing]]). Skipping this step means every fuzzing run restarts cold from the same starting entropy.
- **No ledger, or a ledger nobody checks before triaging.** Without step 3 of the workflow being habitual, "new" triage tickets get opened for already-fixed bugs, burning engineer time re-deriving a root cause that was already documented.

## Terms used

- **Crash triage** — the process of deciding whether a newly found failure is real, actionable, and distinct from known issues.
- **Deduplication (dedup hash / signature)** — a normalized fingerprint (usually derived from a stack trace, or from the specific invariant violated) used to recognize that two superficially different failing inputs share one root cause.
- **Minimization** — reducing a failing input to the smallest/simplest form that still reproduces the failure; automatic in most property-based shrinkers, an explicit tool pass (`afl-tmin`, `-minimize_crash=1`) for raw fuzzer artifacts.
- **Regression corpus / regression suite** — the permanent, version-controlled collection of frozen, minimized, previously-found failing inputs, re-run as fixed assertions on every test run.
- **Seed corpus** — the set of interesting inputs fed to a coverage-guided fuzzer as a starting population for mutation; distinct from the regression suite because it biases *future exploration*, not correctness assertions.
- **Seed reproducibility** — the guarantee that a specific failing input will reproduce identically on any machine, at any point in the future, independent of RNG state, library version, or local cache contents.
- **Shrink vs. minimize** — "shrink" is the property-testing framework's automatic, in-process reduction of a random counterexample; "minimize" is used here as the general/fuzzer-side term for the same goal, often requiring an explicit external tool.
- **Crash ledger** — a lightweight, human-readable log (table, CSV, or issue tracker view) mapping dedup hashes to first-seen date, root cause, fix commit, and the regression test that now guards against it.
- **Won't-fix guard** — a defensive check added for a fuzzer-found failure that's real but outside the system's realistic trust boundary, so it fails safely rather than being "fixed" as if it were a normal bug.
- **Root-causing** — tracing a failure to its actual underlying defect (in the code, or in the oracle/property itself) rather than patching the symptom the fuzzer happened to trip over.

## Going deeper

Sibling lessons in this guide:
- [[L01-why-examples-miss-bugs]] — why the bugs frozen in this lesson's regression suite were invisible to example-based tests in the first place.
- [[L03-reading-the-shrink]] — how the minimal counterexamples this lesson freezes are produced.
- [[L04-property-patterns-playbook]] — distinguishing a real bug from an oracle bug during root-causing (step 5).
- [[L05-stateful-model-based-testing]] — triaging failures from a command-sequence/model-based property is a variant of this workflow: minimize the *sequence*, not just a single value.
- [[L06-coverage-guided-fuzzing]] — where the raw crash artifacts and seed corpora referenced throughout this lesson come from.
- [[L08-generative-tests-in-ci]] — how the regression suite (always-run) is scheduled differently in CI than the exploratory fuzz/property runs (time-boxed).
- [[L09-high-value-fuzzing-targets]] — the trust-boundary reasoning behind the severity triage in step 5 and the pitfalls section.
- [[L10-continuous-fuzzing-program]] — org-wide crash ledger tooling, ownership, and SLAs for triage turnaround at scale.

Existing corpus guides worth cross-referencing:
- [[../testing-strategy/_index]] — where a regression corpus fits in the overall test pyramid/portfolio.
- [[../tdd/_index]] — the "write a failing test first" discipline applied to reverting-then-freezing in step 7.
- [[../writing-good-tests/_index]] — naming and readability standards for the frozen regression cases themselves.
- [[../testing-in-ci/_index]] — running the always-on regression suite versus time-boxed exploratory runs.
- [[../debugging/_index]] — root-causing technique once a minimized failure is in hand.
- [[../concurrency/_index]] — why "flaky" fuzz-found failures are so often real races.
- [[../threat-modeling/_index]] and [[../owasp-top-10/_index]] — calibrating severity and trust boundaries during triage.
- [[../cicd-pipelines/_index]] — persisting corpora and crash artifacts across CI runs without rot.
- [[../code-review/_index]] — reviewing a new regression test the same way you'd review any other test: does it actually fail without the fix?
