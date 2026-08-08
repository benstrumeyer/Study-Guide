# L06 — From Random Inputs to Coverage-Guided Fuzzing

## Intuition

Property-based testing, as you've used it through L01-L05, generates random-ish inputs from generators you designed, and shrinks failures down to something readable. It's powerful, but it's still *blind*. The generator produces an input, the property runs, and the generator has no idea whether that input made the function under test explore a new branch or just retrod the same three lines for the thousandth time. If your parser has a rare `case 0x1F:` deep inside a switch statement, a naive random generator might need billions of tries to stumble into it by chance, because the space of "structurally valid-looking bytes" is astronomically larger than the space of "bytes that hit that one branch."

Coverage-guided fuzzing fixes this by closing the loop. The fuzzer instruments the binary so every input execution reports back *which code it touched* — which branches, which edges in the control-flow graph. Any input that touches a branch nobody has touched before gets kept in a corpus. Future inputs are generated not from scratch, but by *mutating* those corpus members — flipping bytes, splicing two interesting inputs together, incrementing an integer, duplicating a chunk. It's still random, but it's random with memory and a feedback signal. The fuzzer is doing a local search over the input space, guided by "did I discover new territory," the same way a hill-climbing optimizer is guided by a fitness score.

This is a genuine paradigm shift from what you've done so far, not just a new library. Property tests assert one specific claim about behavior ("round-tripping this JSON gives back the same value"). Fuzzers usually assert something much cheaper and more universal: "the program doesn't crash, doesn't panic, doesn't trip a sanitizer, doesn't hang." You trade specificity of the oracle for depth of exploration. The two techniques are complementary, not competing — you'll often see the same generator or the same target function used for both, wired to different harnesses.

## What's actually happening

Under the hood, three pieces move together.

**Instrumentation.** The compiler (or bytecode interpreter, for managed languages) inserts lightweight counters at every basic-block edge. In Rust/C/C++ this is done via LLVM's SanitizerCoverage pass (`-fsanitize-coverage=trace-pc-guard` or similar), producing a bitmap: for each of N edges, has it fired since the last time we reset? Python's Atheris and JS's jsfuzz do the analogous thing at the bytecode or AST level, since there's no LLVM IR to hook into the same way — they instrument via import hooks or source transforms.

Stack-to-engine mapping, since "which tool" is the first practical question:

| Stack | Engine | Instrumentation mechanism |
|---|---|---|
| Rust | `cargo-fuzz` (wraps libFuzzer) | LLVM SanitizerCoverage at compile time |
| C/C++ | libFuzzer or AFL++ | LLVM SanitizerCoverage, or AFL's compiler wrapper |
| Python | Atheris | Bytecode instrumentation via import hooks, libFuzzer engine underneath |
| JavaScript/TypeScript | jsfuzz | AST/bytecode instrumentation via Node's coverage hooks |
| Go | built-in `go test -fuzz` (1.18+) | Compiler-inserted coverage counters, no external tool needed |
| Java/JVM | Jazzer | Bytecode instrumentation, libFuzzer-compatible engine |

They all implement the same loop described below; only the instrumentation mechanism and harness syntax differ. The two dominant *engines* worth distinguishing by name are libFuzzer (in-process, single-binary, the default for cargo-fuzz/Atheris/Jazzer) and AFL++ (traditionally fork-per-input, more configurable mutation strategies, often faster wall-clock throughput on CPU-bound targets once tuned) — most teams start with whichever their stack's tooling defaults to and only reach for the other when they hit a specific limitation.

**The fuzzing engine (libFuzzer, AFL++, Atheris's built-in engine).** This is a driver loop:
1. Pop an input from the queue (initially, the seed corpus).
2. Mutate it (bit flips, arithmetic mutations, dictionary-token insertion, splicing with another corpus entry).
3. Run the target function on the mutated bytes, with coverage tracking reset beforehand.
4. Compare the new coverage bitmap to the global "ever seen" bitmap.
5. If new edges fired: this input is "interesting" — add it to the corpus, union its coverage into the global map.
6. If the process crashed, hung past a timeout, or a sanitizer (ASan/UBSan/MSan) fired: save the input as a crash, stop this iteration.
7. Otherwise: discard the mutated input (or keep it briefly for further micro-mutation) and loop.

```mermaid
flowchart TD
    A["Pop input from queue<br/>(seed corpus initially)"] --> B["Mutate it<br/>(bit flips, splicing, dictionary tokens)"]
    B --> C["Run target function,<br/>coverage tracking reset"]
    C --> D{"Crashed, hung,<br/>or sanitizer fired?"}
    D -->|"Yes"| E["Save as crash artifact, stop iteration"]
    D -->|"No"| F{"New coverage edges fired?"}
    F -->|"Yes"| G["Add input to corpus,<br/>union coverage into global map"]
    F -->|"No"| H["Discard mutated input"]
    G --> A
    H --> A
```
*The coverage-guided fuzzing driver loop: mutate, run, and keep only inputs that discover new coverage or crash.*

This runs at tens of thousands to millions of executions per second for small pure functions, because libFuzzer runs *in-process* — it forks or persists the same process and just calls your target function directly in a loop, rather than spawning a new OS process per input (that's the AFL-classic model, much slower).

**The corpus.** A directory of raw byte files, each one a minimized input that was, at some point, coverage-interesting. The corpus is the fuzzer's institutional memory. A well-seeded corpus (a handful of valid, representative example inputs — a real JPEG header, a real JSON document, a real protobuf blob) collapses the search space enormously versus starting from empty/random bytes, because the mutator is working from something already structurally close to valid, rather than trying to randomly assemble validity from nothing.

The key mental model shift from L01-L05: your PBT generators impose *structure* top-down (you wrote `Arbitrary` combinators that only ever produce well-formed values). A coverage-guided fuzzer imposes *no* structure by default — it treats the input as an opaque byte string and mutates bytes. That's exactly why it's good at finding the bugs your generators would never produce: malformed-but-not-obviously-invalid inputs, off-by-one length prefixes, truncated UTF-8, integer overflows in a length field. Your PBT generators encode your assumptions about what "valid" looks like; the fuzzer doesn't share those assumptions, which is precisely its value — and precisely why the harness function you hand it must be the same parsing/deserialization boundary a real attacker or a real malformed upload would hit, not a pre-validated wrapper around it.

There is a middle ground worth naming here because you'll reach for it constantly: **structure-aware fuzzing**, where you write a custom mutator, or use the `Arbitrary` trait's `arbitrary()` derive (Rust's `arbitrary` crate) to turn raw fuzzer bytes into structured values before calling your function — getting some of PBT's shaping with coverage-guided search underneath. This is the natural next step once vanilla byte-mutation fuzzing plateaus on a structured format (see Pitfalls).

Here's the comparison worth internalizing, because it's the question every new team asks in week one — "don't we already have property tests, why do we need this too":

| | Property-based testing | Coverage-guided fuzzing |
|---|---|---|
| Input source | Your `Arbitrary`/generator, structured top-down | Byte mutation of corpus, structure-agnostic |
| Feedback loop | None — generator doesn't see what the function did | Yes — coverage bitmap steers future mutation |
| Oracle | Specific, semantic (a property you wrote) | Usually generic (crash/panic/sanitizer), can add semantic asserts |
| Runs per second | Hundreds to low thousands (property overhead) | Tens of thousands to millions (in-process, minimal overhead) |
| Finds | Logic bugs, broken invariants, wrong answers | Memory-safety bugs, panics, hangs, resource exhaustion |
| Best against | Business logic, algorithms, data-structure invariants | Parsers, decoders, anything touching untrusted bytes |
| Session length | Seconds in CI, every commit | Minutes to days; benefits compound with time |

Neither replaces the other. A parser deserves both: a PBT round-trip property (L04) to catch semantic corruption on well-formed input, and a coverage-guided fuzz harness to catch crashes on malformed input the generator would never think to produce.

## The workflow

1. **Pick the target function** — the smallest unit that does real parsing/deserialization work and is reachable from an untrusted boundary (network input, file upload, config parse, wire-format decode). Not `main()`, not a CLI wrapper — the actual `parse(bytes) -> T` or `deserialize(bytes) -> T` function.
2. **Write the harness** — a thin function, `fuzz_target(data: &[u8])`, that calls your parser and does *nothing else meaningful*. No setup that depends on external state, no I/O, no reliance on wall-clock time or randomness outside what the fuzzer controls.
3. **Decide the oracle** — usually "doesn't panic / doesn't crash / sanitizer stays quiet" is enough. If you have a cheap invariant (e.g., "parse-then-serialize is idempotent," lifted straight from your L04 round-trip property), assert it inside the harness too — you get PBT-style semantic bugs for free, not just crashes.
4. **Seed the corpus** — drop 5-20 real, valid example inputs into a `corpus/` directory. Pull them from existing test fixtures if you have them; don't hand-write from scratch.
5. **Run locally, time-boxed** — minutes for a smoke check, hours for a real search. Watch the "cov:" and "exec/s" counters climbing.
6. **Triage crashes as they land** — every crash gets minimized automatically by the engine; you reproduce it, understand it, and either fix the target or fix a bad assumption in the harness.
7. **Persist and grow the corpus** — check the minimized corpus into version control (or an artifact store) so the next run starts warm, not cold. This is the seed for L07's regression suite and L08's CI job.

## Produce the artifact

We'll build this for a small Rust deserializer using `cargo-fuzz` (libFuzzer under the hood), since it's the most standard, most-taught stack for this lesson. Atheris (Python) and jsfuzz (JS) equivalents follow the same shape — noted inline.

**Target function** — imagine a tiny length-prefixed record parser, the kind of thing you'd write for a custom binary protocol:

```rust
// src/lib.rs
pub fn parse_record(data: &[u8]) -> Result<Vec<String>, String> {
    if data.len() < 2 {
        return Err("too short".into());
    }
    let count = data[0] as usize;
    let mut pos = 1;
    let mut out = Vec::with_capacity(count);
    for _ in 0..count {
        if pos >= data.len() {
            return Err("truncated count".into());
        }
        let len = data[pos] as usize;
        pos += 1;
        // BUG: no check that pos + len <= data.len() before slicing
        let field = &data[pos..pos + len];
        out.push(String::from_utf8_lossy(field).into_owned());
        pos += len;
    }
    Ok(out)
}
```

**Set up cargo-fuzz:**

```bash
cargo install cargo-fuzz
cargo fuzz init
```

This scaffolds `fuzz/` with a `Cargo.toml` and `fuzz_targets/`. Add the target:

```rust
// fuzz/fuzz_targets/parse_record.rs
#![no_main]
use libfuzzer_sys::fuzz_target;
use my_crate::parse_record;

fuzz_target!(|data: &[u8]| {
    let _ = parse_record(data);
});
```

Register it:

```bash
cargo fuzz add parse_record
```

**Seed the corpus** — a handful of valid records, hand-crafted or dumped from unit tests:

```bash
mkdir -p fuzz/corpus/parse_record
python3 -c "
import sys
# count=2 fields: 'hi' (len 2) and 'bye' (len 3)
data = bytes([2, 2]) + b'hi' + bytes([3]) + b'bye'
open('fuzz/corpus/parse_record/seed1', 'wb').write(data)
"
```

**Run it:**

```bash
cargo fuzz run parse_record -- -max_total_time=120
```

Within seconds on this deliberately buggy example, libFuzzer finds the missing bounds check — `pos + len` can exceed `data.len()`, so the slice `&data[pos..pos+len]` panics with an index-out-of-bounds. Output looks like:

```
thread '<unnamed>' panicked at 'range end index 250 out of range for slice of length 4', src/lib.rs:14:19
==12345== ERROR: libFuzzer: deadly signal
...
Test unit written to fuzz/artifacts/parse_record/crash-3f8a1c9e2b...
```

**Triage the crash:**

```bash
cargo fuzz fmt parse_record fuzz/artifacts/parse_record/crash-3f8a1c9e2b...
# prints the input bytes in a readable form

cargo fuzz run parse_record fuzz/artifacts/parse_record/crash-3f8a1c9e2b...
# reproduces deterministically
```

**Minimize it** — libFuzzer shrinks crashing inputs much like your PBT shrinker did in L03, but byte-by-byte rather than semantically:

```bash
cargo fuzz tmin parse_record fuzz/artifacts/parse_record/crash-3f8a1c9e2b...
```

This typically collapses a 40-byte crashing input down to something like `[1, 255]` — a count of 1 field with a claimed length of 255 against a 2-byte buffer. That minimized 2-byte file *is* your artifact-grade regression case.

**The deliverable directory structure** after a run:

```
fuzz/
  corpus/parse_record/       <- grows as new coverage-interesting inputs are found
    seed1
    a1b2c3...                <- auto-added by the fuzzer
    ...
  artifacts/parse_record/
    crash-3f8a1c9e2b...       <- the crashing input, saved automatically
    minimized-from-...        <- output of tmin
```

That `corpus/` directory plus at least one `crash-*` file plus the minimized reproducer is the artifact this lesson asks for: a working harness, a documented bug it found, and the seed corpus that will keep finding regressions of this shape in the future.

**Atheris equivalent** (Python), for reference — same shape, different syntax:

```python
# fuzz_parse_record.py
import atheris
import sys

with atheris.instrument_imports():
    from my_module import parse_record

def TestOneInput(data):
    try:
        parse_record(data)
    except ValueError:
        pass  # expected, structured rejection is fine

atheris.Setup(sys.argv, TestOneInput)
atheris.Fuzz()
```

Run with `python fuzz_parse_record.py fuzz/corpus/ -max_total_time=120`. The corpus directory and crash-artifact conventions are the same, inherited from libFuzzer's CLI, since Atheris wraps it directly.

## Pitfalls

- **Fuzzing a function that isn't the real boundary.** If your harness calls a wrapper that pre-validates or pre-sanitizes input before handing it to the real parser, you're fuzzing the wrapper's happy path, not the attack surface. Always target the function that touches raw untrusted bytes first.
- **Non-deterministic or stateful targets.** If `parse_record` reads a global counter, touches the filesystem, or depends on system time, the fuzzer's "same input, same coverage" assumption breaks, and crash reproduction becomes flaky — the single most demoralizing failure mode, because you can't retriage what you can't reproduce. Make the harness pure: bytes in, result out, no ambient state.
- **No seed corpus ("cold-start fuzzing").** Starting from empty/random bytes against a format with any structure (JSON, protobuf, a custom binary header) wastes enormous compute reconstructing structural validity by chance. Always seed from real examples.
- **Confusing "found a crash" with "found a security bug."** A panic on malformed input might be entirely acceptable (a `Result::Err` your language turns into a controlled panic in a test harness, but which is caught cleanly in production callers). Read the actual panic, not just the exit code — distinguish "this is a DoS/memory-safety bug" from "this is intentional, structured rejection that only *looks* like a crash under the harness's default panic-abort behavior."
- **Treating byte-mutation as sufficient for high-entropy formats.** Formats with checksums, magic numbers, or length-prefixed nested structures (many real binary/network protocols) are extremely hard for blind byte mutation to satisfy by chance — a single mutated magic-number byte and every subsequent mutation gets rejected at the first check. This is when you reach for structure-aware fuzzing (Rust's `arbitrary` crate, or a custom mutator) rather than concluding "fuzzing doesn't work here."
- **Running once and calling it done.** Fuzzing's value curve is logarithmic — the first minute finds shallow bugs, the next hour finds medium-depth ones, and truly rare paths can take days of continuous execution. A 30-second local smoke run before commit is not the same claim as "we fuzzed this," and shouldn't be marketed as such (see L08 for how continuous fuzzing actually gets time-boxed honestly).
- **Ignoring timeouts and OOM as separate bug classes.** A fuzzer that hangs on an input (catastrophic backtracking in a hand-rolled parser, an accidental infinite loop) or balloons memory (an attacker-controlled "allocate N megabytes" length field) is finding real bugs even without a hard crash. Configure `-timeout=` and `-rss_limit_mb=` deliberately rather than accepting the tool's defaults blindly.
- **Corpus rot.** An un-curated, unminimized corpus balloons over months of CI runs into gigabytes of near-duplicate inputs that slow every subsequent run without adding coverage. Periodically run corpus minimization (`cargo fuzz cmin`, or AFL++'s `afl-cmin`) to collapse it back to the minimal set that preserves total coverage.

## Terms used

- **Coverage-guided fuzzing** — a fuzzing strategy where the engine tracks which code paths (edges/branches) each input exercises and prioritizes mutating inputs that discovered new paths, versus purely random ("blind") fuzzing that has no feedback signal at all.
- **Mutation-based fuzzing** — the generation strategy of taking existing corpus inputs and applying small randomized transformations (bit flips, splices, dictionary insertions) rather than generating inputs from a grammar/spec ("generation-based fuzzing," the mode structure-aware fuzzing partially returns to).
- **Fuzzing harness** — the thin adapter function (`fuzz_target!`, `TestOneInput`, etc.) that hands raw fuzzer-controlled bytes to the real function under test, with no extraneous logic in between.
- **Seed corpus** — the initial set of example inputs (ideally real, valid, representative) placed in the corpus directory before a fuzzing run begins, used both to bootstrap mutation and to shortcut the search past the "structural validity" barrier.
- **Sanitizer** — a compile-time instrumentation pass (AddressSanitizer/ASan, UndefinedBehaviorSanitizer/UBSan, MemorySanitizer/MSan) that turns memory-safety and undefined-behavior bugs, which might otherwise silently corrupt state, into hard, immediately-reported crashes — dramatically increasing what a fuzzer can detect beyond "did the process exit nonzero."
- **Crash minimization (`tmin`/`cmin`)** — automated shrinking of a crashing or corpus input to the smallest byte string that still reproduces the same crash or the same coverage, respectively; the fuzzing-world analogue of the shrinking you studied in L03, but operating on raw bytes instead of semantic structure.
- **Persistent-mode / in-process fuzzing** — running the fuzz loop inside a single long-lived process (as libFuzzer does) instead of forking a fresh OS process per input (as classic AFL does), trading some isolation for orders-of-magnitude higher executions-per-second.
- **Structure-aware fuzzing** — layering a domain-specific `Arbitrary`-style byte-to-value decoder between the raw fuzzer bytes and the target function, so mutations produce structurally-plausible values even for formats with checksums or strict grammars that blind mutation struggles to satisfy.

## Going deeper

- This lesson's harness produces crashes; **[[../L07-triage-to-regression-suite.md|L07]]** is where that crash becomes a permanent, named regression test instead of a file sitting in `fuzz/artifacts/` that nobody remembers six months from now.
- Running fuzzing for 120 seconds locally is a smoke test, not a program; **[[../L08-generative-tests-in-ci.md|L08]]** covers how to time-box continuous fuzzing in CI without either starving it of budget or letting it eat the pipeline.
- Not every function is worth this investment — **[[../L09-high-value-fuzzing-targets.md|L09]]** is the decision framework for where fuzzing pays for itself: parsers, deserializers, and other boundaries where untrusted bytes cross into trusted code.
- Scaling this from one engineer's local harness to an org-wide program (OSS-Fuzz-style continuous infrastructure, build-vs-buy, ROI narrative to leadership) is **[[../L10-continuous-fuzzing-program.md|L10]]**, the architect rung of this ladder.
- The property you might embed inside the harness's oracle (step 3 above) is the same round-trip/idempotence pattern from **[[../L04-property-patterns-playbook.md|L04]]** — fuzzing and property-based testing sharing an oracle is the cleanest way to get semantic bug detection, not just crash detection, out of a fuzz run.
- For the broader security framing of why parsers and deserializers are disproportionately dangerous attack surface, see the **[[../../threat-modeling/_index.md|threat-modeling]]** and **[[../../owasp-top-10/_index.md|owasp-top-10]]** guides — deserialization of untrusted data is a named, recurring category there.
- `cargo-fuzz` is a thin wrapper over LLVM's libFuzzer; if you're working in Go, the standard library's built-in `go test -fuzz` (since Go 1.18) does coverage-guided mutation natively without a separate toolchain — see the **[[../../golang/_index.md|golang]]** guide.
- For the general engineering discipline of writing a good test oracle before you automate the search around it, see **[[../../writing-good-tests/_index.md|writing-good-tests]]**.
