# L06 — Instrumented Testing: IAST and Fuzzing

## Intuition

Picture three ways to find out if a car is safe to drive.

You could read the engineering blueprints and flag every part that looks under-spec'd for the load it'll carry — that's [[static-analysis-sast|SAST]]. You never start the engine, so you flag things that turn out fine in practice and miss things that only show up once metal is actually moving.

You could take the finished car and drive it around a test track, hitting it with the maneuvers a bad driver might attempt — hard braking, sudden swerves — and see what breaks. That's [[dynamic-analysis-dast|DAST]]. You only learn what happens from outside the car; you have no idea *why* the axle cracked or which bolt was loose.

Now imagine a third option: you wire sensors into every joint of the car — strain gauges, thermocouples, accelerometers — and drive it around normally, or let the DAST driver do their test-track routine on top. Now when something goes wrong you don't just see the outside symptom, you see the exact internal path that led to it: which bolt, at what torque, under what load. That's **IAST** — instrumentation riding along inside a running app, watching real code paths execute and confirming, with certainty, when tainted input reaches a dangerous sink.

Then there's a fourth option that doesn't care about blueprints or realistic driving at all: strap the car to a rig that throws thousands of adversarial conditions at it per second — potholes, deflated tires, a passenger who yanks the wheel — and mutates each attempt based on what got the car to react differently last time. That's **fuzzing**, especially the coverage-guided kind. It doesn't know what "safe" means. It just knows the car crashed, and it can tell you exactly which sequence of inputs caused it.

SAST and DAST are the two techniques most teams meet first, and they leave a gap: SAST tells you "this pattern is dangerous" without knowing if an attacker can ever reach it; DAST tells you "this attack worked" without knowing which code executed or why it was reachable. IAST and fuzzing are both answers to "give me runtime truth" — IAST by watching traffic that's already happening, fuzzing by generating adversarial traffic nobody thought to write a test for. Neither replaces a human. Both are how you find the bugs that only exist once the code is actually running.

## What's actually happening

**IAST: instrumentation + taint tracking, live.**

An IAST agent is injected into your application process the same way an APM agent (Datadog, New Relic) is — a Java agent on the JVM, a `sitecustomize.py`/import hook in Python, the .NET Profiler API, a Node.js require hook. It doesn't send any traffic itself.

```bash
# Java: the agent attaches at JVM startup, no code changes to the app itself
java -javaagent:/opt/contrast/contrast.jar -jar app.jar
``` Instead it hooks two categories of code:

- **Sources** — places untrusted data enters: HTTP request params, headers, cookies, file uploads, query strings, deserialized request bodies.
- **Sinks** — places that data could do damage if unsanitized: SQL execution, shell exec, file path construction, deserialization calls, HTML output, LDAP/XPath queries, redirect URLs.

A few concrete source→sink pairs, the kind an IAST engine ships pre-wired for:

| Vuln class | Source | Sink |
|---|---|---|
| SQL injection | request param / body field | `Statement.execute()`, raw query builder |
| Stored/reflected XSS | request param, DB read of prior user input | unescaped HTML template output |
| Path traversal | filename param, uploaded file name | `File.open()`, `os.path.join()` used without normalization |
| SSRF | URL param, webhook target field | outbound HTTP client call |
| Insecure deserialization | request body, message-queue payload | `ObjectInputStream.readObject()`, `pickle.loads()` |

As real traffic flows through the app — your functional test suite, a QA engineer clicking around staging, or a DAST scanner running its attack payloads against the same environment — the agent tracks whether a value that originated at a source reaches a sink without passing through a recognized sanitizer in between. If it does, IAST reports a **confirmed** finding: not "this looks like it could be SQL injection" (SAST's hedge) but "request `POST /search {q: "..."}` at 14:32:07 caused this exact tainted string to reach `Statement.execute()` at `SearchDao.java:88`, unsanitized." You get the stack trace, the triggering HTTP request, and proof of reachability, all in one artifact.

The catch is right there in the description: **IAST only sees what gets exercised.** If no test, no QA pass, and no DAST scan ever sends a request that reaches a given code path, IAST is silent about it — not because the path is safe, but because nobody drove past that pothole. This is the opposite failure mode from SAST, which sees every line of source whether it's ever executed or not. IAST trades completeness for confidence.

(IAST's runtime-hooking technology is the same lineage as RASP — Runtime Application Self-Protection — which uses identical instrumentation but to *block* dangerous sink calls in production instead of just reporting them in test. IAST is the test-time observer; RASP is the prod-time bouncer. Different guide, same family tree.)

**Fuzzing: adversarial input generation, with feedback.**

Fuzzing feeds a target — a function, a file parser, a network protocol handler, a CLI, an API endpoint — a stream of malformed, oversized, boundary-violating, or randomly mutated inputs, and watches for a crash, hang, assertion failure, or sanitizer trip. The simplest form (dumb/random fuzzing) just throws garbage and hopes. **Coverage-guided fuzzing** — AFL++, libFuzzer, Go's native `testing.F`, Atheris for Python, Jazzer for Java — is smarter: the binary is compiled or instrumented to emit a coverage signal (which branches executed) on every run, and the fuzzer keeps mutated inputs that reach *new* code paths while discarding ones that don't. This is why it's called "instrumented" too — it's not blind mutation, it's mutation steered by a feedback loop, the same way IAST is taint-tracking steered by live traffic instead of static assumption.

There's a third flavor worth knowing: **structure-aware / grammar fuzzing**, which mutates inputs while respecting a known format (valid JSON shape, valid protobuf, a file's magic-byte header) so the fuzzer doesn't waste all its time getting rejected at the parser's front door. And **API/property-based fuzzing** — tools like RESTler or Schemathesis — walk an OpenAPI/Swagger spec and mutate parameter values, header combinations, and call sequences against a live API, which is the closest fuzzing gets to looking like DAST.

Pair fuzzing with **sanitizers** (AddressSanitizer, UndefinedBehaviorSanitizer, MemorySanitizer in C/C++; Go's race detector) and silent memory corruption becomes a loud, immediate crash instead of a subtle heap-corruption bug that surfaces three requests later. Without a sanitizer, a fuzzer can walk right past a use-after-free that happens not to crash on this particular run.

```bash
# Compile the harness with ASan built in, so memory corruption crashes loudly
clang -fsanitize=address,fuzzer harness.c -o harness_fuzzer
./harness_fuzzer -max_total_time=60
```

Fuzzing routinely finds bug classes that neither SAST nor DAST catch well: unbounded recursion and stack exhaustion, catastrophic-backtracking regexes (ReDoS), integer overflow that leads to out-of-bounds access, parser differentials (two components disagreeing on what a malformed input means — classic request-smuggling root cause), and deserialization edge cases that only misbehave on a specific malformed byte sequence a human would never think to write by hand.

## The workflow

**IAST, step by step:**

1. Pick an instrumentation agent for your stack (Contrast Security, Checkmarx IAST/Seeker, or an open-source OpenTelemetry-based taint hook, depending on language).
2. Deploy the agent in QA or staging — not production. The overhead (10-30%+ latency in many agents) and the fact that it's meant to observe test traffic, not real users, rule out prod. That's RASP's job.
3. Wire it in *underneath* whatever traffic already exists: your functional/regression test suite, manual QA passes, and — this is the multiplier — any DAST scan you already run. Running your DAST scanner against an IAST-instrumented staging environment gets you DAST's attack coverage plus IAST's exact-line confirmation in one pass.
4. Review the findings dashboard. Each finding carries a taint path (source → intermediate calls → sink) and the literal request that triggered it. Triage is fast because there's no "is this reachable?" question left to answer — reachability is the whole point of the finding.
5. File confirmed findings as tickets with the stack trace attached; treat "no findings" as "no findings *in the paths we exercised*," not "clean," and track functional-test/QA coverage as a proxy for IAST coverage.

**Fuzzing, step by step:**

1. Pick a target that parses or processes untrusted input directly: a custom parser, a deserializer, a file-format reader, an auth-header parser, an image/document decoder. Anything doing manual string/byte indexing is a good candidate.
2. Write a **harness** — a thin function that takes fuzzer-controlled bytes and calls the target with them, isolated from network I/O, global mutable state, and non-determinism (those break reproducibility).
3. Seed the corpus with a handful of valid, representative inputs. Without this, a coverage-guided fuzzer can burn hours just getting past a magic-byte or format check before it ever reaches the interesting logic.
4. Run the fuzzer for a sustained window — minutes in a quick local check, hours to days in a real campaign (this is why OSS-Fuzz runs continuously rather than per-commit).
5. Triage crashes: dedupe by stack hash (the same root cause often produces dozens of "unique" crash files), minimize each reproducer to the smallest input that still triggers it, and file a bug with the minimized input attached.
6. Save the crash-inducing inputs into a **regression corpus** that gets replayed on every future run — cheap, deterministic, and it turns "found a scary bug once" into "this bug can never silently come back."

**Where each one fits, side by side:**

| Technique | Needs live traffic? | Finds | Doesn't find | Best target |
|---|---|---|---|---|
| SAST | No | Dangerous patterns in source | Reachability, runtime behavior | Whole codebase, every commit |
| DAST | Yes (its own attacks) | Exploitable behavior from outside | Why it's vulnerable, unexercised paths | Running app, black-box |
| IAST | Yes (someone else's traffic) | Confirmed taint flows to known sinks (SQLi, XSS, path traversal, SSRF) | Anything not exercised; crash/logic bugs with no dangerous sink | QA/staging, riding on top of tests or DAST |
| Fuzzing | No (generates its own) | Crashes, hangs, memory corruption, DoS conditions | Logic/auth vulns with no crash signal, unless the harness has an oracle for them | A single parser/function/endpoint, deeply |

Note the CI economics difference: IAST runs inline with your existing test execution stage — it's opportunistic, it doesn't need extra time budget beyond what your tests already take. Fuzzing needs sustained CPU time to find rare bugs, so it almost never belongs as a blocking PR gate (see [[../cicd-pipelines/_index|cicd-pipelines]] and L08 on pipeline placement). The right shape is a continuous or nightly fuzzing lane (OSS-Fuzz-style) that accumulates a regression corpus, with only *replay of that saved corpus* wired into CI as a fast, deterministic gate.

**Picking a fuzz target is a judgment call, not a default.** Fuzz the boundary where untrusted bytes first meet your code, not internal business logic three calls deep. Good candidates share a shape: they take a byte string or structured blob straight from a source you don't control (HTTP body, uploaded file, message-queue payload, a config file another team writes) and do manual, low-level work on it — string slicing, index arithmetic, casting, recursive descent. A function that just calls `json.Unmarshal` into a well-typed struct and moves on isn't a great target; the struct decoder is already fuzzed upstream by its maintainers. A function that hand-parses a custom wire format, header syntax, or binary layout on top of that decoded data is exactly where hand-written bugs like the one below live.

Tooling differs by language but the shape of the workflow doesn't: Go ships coverage-guided fuzzing in the standard `testing` package since 1.18 (no dependency needed); Python's [Atheris](https://github.com/google/atheris) and Java's [Jazzer](https://github.com/CodeIntelligenceTesting/jazzer) both wrap libFuzzer under a thin language-specific API; C/C++ typically pairs libFuzzer or AFL++ directly with ASan/UBSan since memory-safety bugs are the whole point in those languages. If your target is an HTTP API rather than a single function, structure-aware tools like Schemathesis (walks an OpenAPI spec, mutates params and header combinations) get you fuzzing coverage without writing a harness by hand at all — closer in spirit to DAST than to unit-level fuzzing, but instrumented and mutation-driven rather than payload-list-driven.

## Produce the artifact

Here's a realistic target: a Go function that parses an HTTP `Range` header (`bytes=0-499,500-999`), the kind of hand-rolled parser every web framework has somewhere.

```go
// parser.go
package parser

import (
	"fmt"
	"strconv"
	"strings"
)

// ParseRange parses HTTP-style Range headers like "bytes=0-499,500-999"
// into byte-offset pairs.
func ParseRange(header string, size int64) ([][2]int64, error) {
	if !strings.HasPrefix(header, "bytes=") {
		return nil, fmt.Errorf("invalid range unit")
	}
	spec := header[len("bytes="):]

	var ranges [][2]int64
	for _, part := range strings.Split(spec, ",") {
		dash := strings.IndexByte(part, '-')
		startStr := part[:dash]   // BUG: dash can be -1
		endStr := part[dash+1:]   // BUG: same

		start, err := strconv.ParseInt(startStr, 10, 64)
		if err != nil {
			return nil, fmt.Errorf("bad start: %w", err)
		}
		end, err := strconv.ParseInt(endStr, 10, 64)
		if err != nil {
			return nil, fmt.Errorf("bad end: %w", err)
		}
		ranges = append(ranges, [2]int64{start, end})
	}
	return ranges, nil
}
```

The bug: if a comma-separated segment has no `-` at all (`strings.IndexByte` returns `-1`), then `part[:dash]` becomes `part[:-1]`, which is a **slice-bounds-out-of-range panic** in Go, not a clean error. A malformed `Range` header — `bytes=` with an empty spec, or `bytes=garbage` — takes the whole request-handling goroutine down.

**The fuzz harness** — Go has coverage-guided fuzzing built into the standard toolchain since 1.18, no extra dependency needed:

```go
// parser_fuzz_test.go
package parser

import "testing"

func FuzzParseRange(f *testing.F) {
	// seed corpus: valid and near-valid examples
	f.Add("bytes=0-499")
	f.Add("bytes=0-499,500-999")
	f.Add("bytes=-500")
	f.Add("bytes=500-")

	f.Fuzz(func(t *testing.T, header string) {
		// the target should never panic, no matter the input —
		// returning an error is fine, crashing is not.
		_, _ = ParseRange(header, 1000)
	})
}
```

Run it:

```
go test -fuzz=FuzzParseRange -fuzztime=60s ./...
```

Within seconds this finds a crashing input — something like `bytes=` or `bytes=x` (a segment with no `-`) — and Go automatically minimizes and saves the reproducer to `testdata/fuzz/FuzzParseRange/<hash>`, e.g.:

```go
func FuzzParseRange(f *testing.F) {
    ...
    f.Add("bytes=")
}
```

Running `go test ./...` from then on replays that saved corpus entry every time — the crash can never silently regress back in. That's the deterministic, cheap CI gate mentioned above; the *campaign* that found it doesn't need to re-run in CI, only the *fixed input set*.

The fix is the boring, correct one: check for `dash == -1` and return an error instead of indexing.

```go
dash := strings.IndexByte(part, '-')
if dash < 0 {
	return nil, fmt.Errorf("malformed range part: %q", part)
}
```

Wire the *campaign* — as opposed to the cheap regression replay — into a separate, non-blocking nightly lane rather than the PR pipeline:

```yaml
# .github/workflows/fuzz-nightly.yml
name: nightly-fuzz
on:
  schedule:
    - cron: "0 9 * * *"   # daily, off the PR critical path
jobs:
  fuzz:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: "1.22" }
      - run: go test -fuzz=FuzzParseRange -fuzztime=30m ./...
      - name: upload any new crashers
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: fuzz-crashers
          path: testdata/fuzz/
```

The PR-blocking job stays cheap: `go test ./...` alone, which replays whatever's already saved under `testdata/fuzz/` in milliseconds. The nightly job is where new time is spent hunting; a hit there gets triaged and its minimized input committed into the repo, becoming tomorrow's instant regression check.

**Notes on how an IAST agent would have flagged this differently — or not at all.**

Run the *unfixed* `ParseRange` behind a real HTTP handler in an IAST-instrumented staging environment, and drive a QA pass or DAST scan at it. Two outcomes are worth contrasting:

- If nothing in your QA script or DAST payload set happens to send a `Range` header with a dash-less segment, IAST reports nothing — the path was never exercised. This is the coverage blind spot in action: a fuzzer finds this in about three seconds because it doesn't need anyone to have thought of the input in advance; IAST needs the input to already be part of someone's traffic.
- Even if traffic *did* hit that exact malformed value and the handler panicked, most IAST taint engines are built to detect **source-to-sink flows for known vulnerability classes** — SQL injection, XSS, path traversal, command injection, SSRF, insecure deserialization. A panic from a slice-bounds violation has no dangerous *sink* in the taint sense (no `exec()`, no `Statement.execute()`, no filesystem write) — it's a pure availability/logic bug, not a taint flow. Depending on the vendor, that crash might surface as a generic "unhandled exception" reliability signal in APM-adjacent tooling, but it's not IAST's core finding type, and a team relying on IAST alone would likely miss it entirely.

Flip the example around and the asymmetry runs the other way: if `startStr` were instead concatenated directly into a SQL query (`"SELECT * FROM chunks WHERE start = " + startStr`), a fuzz harness on `ParseRange` alone would never notice — there's no crash, no sanitizer trip, nothing for the fuzzer's default oracle (a crash) to catch. IAST, watching the same tainted string flow from the HTTP source into `Statement.execute()`, flags it immediately and with certainty. **Fuzzing needs an oracle, and "did it crash" is the cheap default one; anything without a memory-safety or hang signature — auth bypass, injection, business-logic abuse — needs either a purpose-built assertion in the harness or a different technique entirely (IAST, or a human, per L07).**

That's the actual lesson of pairing them: fuzzing is deep and cheap on a narrow slice (one parser, exhaustively), IAST is broad and cheap on whatever traffic already flows, and each one's blind spot is close to the other's strength.

## Pitfalls

- **Fuzzing finds crashes, not automatically "vulnerabilities."** A panic might be an annoying bug with zero security impact, or it might be an exploitable heap overflow. Without sanitizers (ASan/UBSan) attached, you often can't tell which from the crash alone — triage has to classify severity, not just count crash files.
- **IAST's coverage is only as good as the traffic underneath it.** Treat "zero IAST findings" as "zero findings in code paths we exercised," and track functional/QA/DAST coverage as the real proxy metric — not the finding count.
- **IAST agent overhead is real.** 10-30%+ latency instrumentation is normal for taint-tracking agents. Scope it to QA/staging; never bolt it onto a production or load-test environment expecting realistic numbers.
- **Non-deterministic harnesses break fuzzing.** A target that touches the network, reads wall-clock time, or depends on goroutine/thread scheduling will produce crashes that can't be reliably reproduced or minimized. Isolate pure logic into the harness; mock or strip everything else.
- **No seed corpus wastes the campaign.** A coverage-guided fuzzer given zero example inputs can spend its entire budget failing a magic-byte check instead of reaching real parsing logic. Seed with a handful of valid, realistic samples every time.
- **Duplicate crashes flood triage.** One root cause commonly produces dozens of superficially "unique" stack traces. Dedupe by stack hash (most fuzzing frameworks do this automatically) before a human looks at anything — see L09 on triage at scale.
- **IAST is not a DAST replacement.** IAST requires your own instrumented environment and your own test traffic; it tells you nothing about what an attacker with zero code or environment access can see from outside. Keep both in the pipeline; they answer different questions (see L05).
- **Fuzzing does not belong as a blocking PR gate.** Finding rare crashes needs sustained CPU-hours, which a per-PR check can't afford — either it times out and finds nothing useful, or it gets disabled the first time it's inconvenient. Run it continuously/nightly and gate CI only on replaying the accumulated regression corpus (fast, deterministic).
- **A fuzzing corpus nobody triages is a rotting backlog.** Standing up a fuzzer is easy; someone has to own reading the crash queue, minimizing reproducers, and filing tickets, or the campaign becomes theater.

## Terms used

- **CWE/CVSS** — the taxonomy (CWE) and severity score (CVSS) behind what a "finding" is; see L01.
- **SAST** — static source-level scanning for dangerous patterns, no execution; see L02.
- **DAST** — black-box attack testing against a running app from outside; see L05.
- **IAST** (Interactive Application Security Testing) — runtime agent instrumentation that watches real traffic and confirms taint flows from source to sink with an exact stack trace and triggering request.
- **RASP** (Runtime Application Self-Protection) — the production-facing sibling of IAST: same instrumentation, but blocking dangerous sink calls live instead of reporting them in test.
- **Fuzzing** — automated generation of malformed/adversarial input fed to a target to trigger crashes, hangs, or sanitizer trips.
- **Coverage-guided fuzzing** — fuzzing that uses runtime coverage feedback (which branches executed) to steer mutation toward unexplored code, rather than mutating blindly.
- **Structure-aware / grammar fuzzing** — fuzzing that respects a known input format so mutated inputs still pass initial parsing checks.
- **Sanitizer** (ASan/UBSan/MSan) — compile-time instrumentation that turns silent memory corruption into an immediate, loud crash.
- **Taint tracking** — following untrusted data from where it enters (source) to where it's used dangerously (sink) through intermediate code.
- **Source / sink** — a source is where untrusted input enters (HTTP params, headers, files); a sink is a dangerous operation (SQL exec, shell exec, deserialization, HTML output).
- **Corpus / seed corpus** — the set of example inputs a fuzzer starts from and the set of crash-inducing inputs it accumulates and replays going forward.
- **Harness** — the thin wrapper function that connects fuzzer-controlled bytes to the target function under test.
- **Oracle** — the rule a fuzzer uses to decide "this input is interesting/bad" — by default, a crash; anything else (a logic bug, an auth bypass) needs a purpose-built assertion.
- **ReDoS** — regular-expression denial of service via catastrophic backtracking, a common fuzzing find.
- **Minimized reproducer** — the smallest input that still triggers a given crash, produced automatically by most modern fuzzers to make triage tractable.

## Going deeper

- [[../owasp-top-10/_index|owasp-top-10]] — the vulnerability classes IAST's taint engine is built to recognize (SQLi, XSS, SSRF, deserialization).
- [[../threat-modeling/_index|threat-modeling]] — deciding *which* parsers and endpoints are worth a fuzzing campaign in the first place.
- [[../testing-in-ci/_index|testing-in-ci]] and [[../cicd-pipelines/_index|cicd-pipelines]] — where the IAST-riding-on-QA-traffic pattern and the fuzzing-regression-corpus-replay pattern actually get wired into automation.
- [[../testing-strategy/_index|testing-strategy]] — how fuzz harnesses and IAST coverage relate to your broader test pyramid.
- [[../github-actions/_index|github-actions]] — for standing up a nightly fuzzing workflow separate from your PR-blocking test job.
- [[../software-quality-metrics/_index|software-quality-metrics]] — treating fuzz corpus growth and IAST traffic coverage as metrics worth tracking, not just pass/fail gates.
- Real tools to know by name: **OSS-Fuzz** (Google's free continuous fuzzing for open source), **libFuzzer** and **AFL++** (C/C++), Go's native `testing.F` (stdlib since 1.18), **Atheris** (Python, libFuzzer-based), **Jazzer** (JVM), **Contrast Security** / **Checkmarx Seeker** (commercial IAST), **RESTler** and **Schemathesis** (spec-driven API fuzzing).
- Sibling lessons: ← [[./L05-attacking-your-own-app-dast|L05 Attacking Your Own Running App: DAST]] and ← [[./L02-reading-a-sast-report|L02 Reading a SAST Report]] for the two techniques IAST sits between; → [[./L07-human-layer-pentesting-red-teaming|L07 The Human Layer]] for the business-logic and auth-bypass bugs neither IAST nor fuzzing has an oracle for; → [[./L08-wiring-into-the-pipeline|L08 Wiring It Into the Pipeline]] for exactly where each of these lanes lives in your SDLC; → [[./L09-triage-at-scale-signal-noise-slas|L09 Triage at Scale]] for crash-dedup and finding-SLA mechanics at volume; → [[./L10-architect-org-wide-security-program|L10 The Architect]] for deciding, org-wide, whether IAST and continuous fuzzing are worth the operational cost for your risk tier.
