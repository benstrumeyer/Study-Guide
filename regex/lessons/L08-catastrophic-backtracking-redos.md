# Catastrophic Backtracking and ReDoS

> **The dark side of backtracking**: Nested or overlapping quantifiers let a single crafted non-matching string force the engine to attempt an astronomical number of partitions before giving up — a Denial of Service vulnerability over untrusted input, and one of the only security bugs a pattern author can introduce by accident.

**Tier:** Advanced  ·  **Lesson handle:** A nested-quantifier pattern that matches a benign short string instantly and hangs on a longer crafted non-matching one, followed by a rewritten version (or atomic-group version) that returns fast — plus a written note on whether an RE2-family engine is appropriate given your input trust level.

---

## Intuition

Picture a combination lock — not the simple three-dial kind on a gym locker, but an adversarial one where every dial has a hundred positions and the lock has been secretly rigged to make you try every possible combination before it will tell you "wrong." Worse: you don't know how many dials there are until you've already started spinning. A well-meaning locksmith (the engine) tries every configuration in order. The first time, with a three-digit code, that's a thousand attempts — fast. The second time, with a thirty-digit code, that's 10^30 attempts — the heat death of the universe.

That is catastrophic backtracking. The "dials" are the independent choices a backtracking regex engine makes when a quantifier-wrapped group can match its content in multiple ways. Most of the time the engine finds the combination immediately and you never notice the dials exist. But when you write a pattern where a group that can match character sequences of different lengths is itself wrapped in a quantifier — and the same characters are eligible at every level — you have built an adversarial combination lock inside your pattern. Hand it a long string that almost but not quite matches, and the engine will dutifully spin every dial before admitting defeat.

This is not a corner case. It is a catalogued vulnerability class. Security databases contain hundreds of entries where real production services went down because an attacker sent a string that was slightly wrong.

---

## What's actually happening

### The backtracking contract

When a backtracking engine runs `(a+)+` against the string `"aaaa!"`, it is making a series of choices. Each choice is: "how many `a` characters does this particular repetition of the outer group consume?" The outer `+` says "one or more repetitions of the group." The inner `a+` says "one or more `a` characters per repetition." So the full match of `"aaaa"` before the `!` could be divided as:

- One repetition eating all four `a`s: `[aaaa]`
- Two repetitions: `[aaa][a]`, `[aa][aa]`, `[a][aaa]`
- Three repetitions: `[aa][a][a]`, `[a][aa][a]`, `[a][a][aa]`
- Four repetitions: `[a][a][a][a]`

That is already eight partitions for four characters. The count of distinct ways to partition N identical characters among one-or-more groups, each of one-or-more characters, follows a combinatorial explosion. For N=10 the number of partitions is in the hundreds. For N=20 it is in the tens of thousands. For N=30 or N=40 — a string length you might see in a username field or email address — it is comfortably in the billions or trillions.

The engine works through these partitions depth-first. When none of them lead to a complete match (because the `!` is still there, unmatched, at the end), it has to exhaust every single one before concluding "no match." The result is a match attempt that takes time proportional not to the length of the input but to an exponential function of it.

### The patterns that trigger it

There are several canonical shapes that produce this behavior. They all share the same structural feature: **a quantified group contains tokens that can match the same characters as the surrounding context, creating ambiguity about how to partition the input.**

**Nested quantifiers over the same character class:**

```
(a+)+
(a*)*
(\w+)+
(\d+\s*)+
```

These are the textbook cases. The outer quantifier and the inner quantifier compete over the same characters. Every string of `a`s (or word characters, or digits) has exponentially many ways to be divided among the repetitions.

**Overlapping alternation inside a quantifier:**

```
(a|aa)+
(a|a?b)+
(\w|\w\s)+
```

These are subtler. Alternation branches that share a prefix — or where one branch can match what another branch can match combined with adjacent characters — create the same combinatorial explosion. The engine tries matching `a` for one iteration, then `a` again, and also tries matching `aa` for one iteration. When it fails at the end and backtracks, both branches are available at every step, multiplying the search space.

**The `.*` trap:**

```
(.*)*
(.+)+
(.*)+
```

These look almost too simple to be dangerous, but `.*` can match any character any number of times, including zero. `(.*)* ` on a string of length N has a number of ways to partition the match (including zero-length matches at each step) that grows even faster than `(a+)+`. This pattern frequently appears when someone tries to write a "match anything" inner group inside a repeat.

**Catastrophic alternation:**

```
^(a+|b+)*$
^(\w+|\d+)+$
```

These arise in validators. The two branches overlap (every `\d` is also a `\w`), and the trailing anchor that requires a full match is what forces exhaustive backtracking — without the `$`, the engine can succeed on a prefix and stop. The `$` means it has to fit the entire string, so on a non-matching tail it backtracks through everything.

### Why test strings feel instant

When you test your pattern in a browser tool or a unit test, you typically test strings that match or that fail at obvious positions. A ten-character test string with a valid structure resolves in microseconds regardless of whether the pattern has a catastrophic structure — the engine finds a partition that works immediately, or fails immediately at character 2. You never witness the exponential behavior because you never trigger the exhaustive backtrack.

The crafted pathological input is always a long string that would match if only the last character were different. For `(a+)+b`, the trigger is `"aaaaaa...a!"` — a run of `a`s followed by a character that cannot match `b`. The engine works through every partition of the `a`s before concluding failure. The longer the run, the more partitions, the longer it takes.

A rough mental model for the prediction skill: if you see a quantifier wrapping a group, ask "can the characters the group eats also be eaten by repeating the outer quantifier with a different internal split?" If yes, the pattern is potentially catastrophic. If you then ask "can the pattern reach a state where the engine has consumed a long prefix that almost worked but the last character can never match?" and the answer is also yes, you have found a ReDoS candidate.

### ReDoS: the security framing

ReDoS stands for Regular-expression Denial of Service. It is an application-layer resource exhaustion attack. The attacker does not need special privileges, network access to sensitive endpoints, or knowledge of your database schema. They need to know (or guess) that your application:

1. Accepts string input from the network.
2. Runs that input against a regex somewhere in the request path.
3. That regex contains a catastrophic structure.

The attack payload is cheap to generate — a few dozen identical characters followed by a mismatch character — and expensive to process. A single HTTP request with a carefully chosen fifty-character string can keep a CPU core busy for seconds or minutes. With a handful of concurrent requests it can saturate a server entirely.

The vulnerability does not require the attacker to see your source code. Given any input field that exhibits a sudden slowdown when you send a long near-match string, the catastrophic structure can be inferred. Automated scanners (like `vuln-regex-detector` and static analysis tools built into linters) search for it structurally in source code without needing to execute it.

This matters especially in:

- **Input validation layers.** The very place you use regex to protect your system is where you have exposed it.
- **User-supplied patterns.** If your application lets users write their own search expressions or filters, and you compile and run those patterns directly, the attacker controls the pattern itself.
- **Log parsers, API gateways, firewalls.** High-traffic paths that process untrusted content against fixed patterns.

### Defenses

There are four categories of defense, and they are not mutually exclusive. You typically want at least two.

**1. Rewrite the pattern to remove ambiguity.**

This is always the correct first instinct, because it fixes the problem in the pattern rather than routing around it. The goal is to eliminate the situation where the same characters can be divided among repetitions in multiple ways.

`(a+)+` arises when someone wants "one or more groups of one or more a's." But what you almost certainly mean is just "one or more a's": `a+`. The outer grouping with its own quantifier is structurally redundant for matching purposes and catastrophic for backtracking purposes. Collapse it.

`(\w+\s*)+` intended to match a sequence of words with optional spaces is better written as `\w+(\s+\w+)*`, which makes the structure unambiguous: a leading word, then zero or more (space-then-word) pairs. The characters eligible for each part of the pattern are disjoint, so there is no partition ambiguity.

`(a|aa)+` intended to match one or more a's is again just `a+`. The alternation branch `aa` is strictly subsumed by running `a+` twice.

`^(\w+|\d+)+$` intended to validate that a string is alphanumeric is just `^\w+$`. The overlapping branches and the outer quantifier are both unnecessary.

When you reduce the pattern, also ask whether the reduction changes the semantics. Sometimes the inflated pattern was an attempt to express something genuinely complex that got mangled. If so, express that complexity differently — use anchors and disjoint character classes rather than overlapping alternation.

**2. Possessive quantifiers and atomic groups.**

Some engines (PCRE, Java, some flavors via extension) provide possessive quantifiers and atomic groups as explicit escape hatches from backtracking.

A possessive quantifier looks like `a++` or `\w++`. It behaves like the greedy version — it takes as much as it can — but it refuses to give any of it back. Once it has matched, that match is locked in. If the overall match fails downstream, the engine does not backtrack into the possessive quantifier. This prevents the combinatorial explosion by short-circuiting the choices: there is only one choice to make (take everything), and it is irreversible.

An atomic group is written `(?>...)`. It is the group-level version of the same idea: once the engine exits the group successfully, it will not backtrack into it to try alternative ways the group could have matched. `(?>a+)+` is equivalent to `a+` for catastrophic-backtracking purposes because the atomic group ensures the inner `a+` can only be matched in one way — greedily and finally.

The trade-off is that possessive quantifiers and atomic groups can change whether a pattern matches at all in certain cases. If you have a pattern where correct behavior requires the engine to backtrack into a group (to try a shorter match that lets a later token succeed), making that group atomic will break the pattern. Use them when you have established that the group's greedy match is always the right one.

Critically: **JavaScript does not support possessive quantifiers or atomic groups in its standard `RegExp`.** Neither does Python's `re` module (though the `regex` third-party module adds them). If you are writing patterns for JavaScript or standard Python regex, these tools are not available, and rewriting is your primary defense.

**3. Bound input length.**

Before the pattern ever runs, check the length of the input string. If you are validating a username and usernames cannot be longer than sixty characters, reject anything over sixty characters before calling the regex engine. A catastrophic pattern on a sixty-character input might take tens of milliseconds; on a ten-thousand-character input it might take hours. The length bound is a hard ceiling on the exploitable damage.

This is a defense-in-depth measure, not a fix. A sixty-character catastrophic input can still cause noticeable latency. But it reduces the severity from "server goes down" to "this request is slow."

**4. Use a linear-time engine.**

This is the architectural defense. Some regex engines are implemented using a different algorithm — converting the pattern to a non-deterministic finite-state automaton and simulating all possible states in parallel — that guarantees the match time is linear in the length of the input. No matter how pathological the pattern, no matter how crafted the input, the engine will return in O(n) time where n is the length of the string.

The most widely used linear-time engine family is RE2, originally developed at Google. Go's standard `regexp` package is built on RE2's algorithm. There are RE2 bindings for C++, Python (`google-re2`, `re2` packages), Ruby, and other languages.

The trade-off is real: RE2-family engines achieve linear time by not supporting features that require backtracking to implement correctly. Specifically:

- No backreferences (`\1`, `\k<name>`)
- No lookbehind assertions (positive or negative)
- Some flavors also drop possessive quantifiers and atomic groups (they are not needed, since the engine does not backtrack at all)

Lookaheads are supported in some RE2 implementations and not others.

If your use case requires backreferences — for example, matching an opening and closing HTML-like tag `<(\w+)>.*?</\1>` — you cannot use an RE2-family engine. For most validation, extraction, and log-parsing tasks, backreferences are unnecessary, and the switch is safe.

The decision tree is:

- Is the input trusted (internal data, test fixtures, developer-written patterns)? A backtracking engine is fine; fix catastrophic patterns if you notice them.
- Is the input untrusted (user-supplied strings, network data)? Use an RE2-family engine if your language supports it and your patterns don't need backreferences. If you must use a backtracking engine, enforce a length bound, review all patterns for catastrophic structure, and never run user-supplied patterns directly.
- Is the pattern itself user-supplied (a search filter feature)? RE2 is strongly preferred. If you must use a backtracking engine, run the pattern compilation in a separate process with a strict timeout so it cannot take down your main service.

```mermaid
flowchart TD
    A{"Is the input trusted?<br/>(internal, developer-written)"} -->|Yes| B["Backtracking engine is fine;<br/>fix catastrophic patterns if spotted"]
    A -->|No, untrusted network/user input| C{"Does the pattern need<br/>backreferences or lookbehind?"}
    C -->|No| D["Prefer an RE2-family engine<br/>(linear time, guaranteed)"]
    C -->|Yes| E["Enforce a strict length bound<br/>and audit for catastrophic structure"]
    A -->|"Yes, and the PATTERN itself<br/>is user-supplied"| F["Strongly prefer RE2;<br/>else compile in an isolated worker<br/>with a hard timeout"]
```

*Engine choice is driven by who controls the input and who controls the pattern, not by feature preference.*

---

## The workflow (copy this)

1. **Read the pattern for the structural trigger.** Scan every quantifier. For each one, ask: "Does the repeated token or group contain a quantifier of its own?" If yes, flag it. Then ask: "Can the outer quantifier's repetitions consume the same characters as the inner quantifier in more than one way?" If yes, you have a candidate for catastrophic backtracking.

2. **Check for overlapping alternation inside a quantifier.** For each `(A|B)+` or `(A|B)*`, ask: "Is there a string that both `A` and `B` can match, or that `AB` can match the same way as `AA` or `BB`?" If yes, flag it.

3. **Construct the pathological input manually.** Take the character(s) the inner quantifier matches. Build a string of twenty to forty of them. Append a character that cannot possibly match the token that follows the quantified group. For `(a+)+b`, the payload is `"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa!"`. For `(\w+)+@`, the payload is `"abcdefghijklmnopqrstuvwxyzabcde?"`.

4. **Test the pathological input.** Run your pattern against it. If it returns in under a millisecond, the pattern is probably safe (or N=30 is not yet long enough to be visible — try N=50). If it hangs for a second or more, you have confirmed catastrophic backtracking.

```python
import re, time

pattern = re.compile(r'(a+)+b')
payload = "a" * 30 + "!"   # 30 a's, no trailing 'b' — never matches

start = time.perf_counter()
pattern.match(payload)
print(f"{time.perf_counter() - start:.3f}s")   # climbs toward "forever" as N grows
```

5. **Rewrite.** Eliminate the nesting by collapsing redundant quantifiers, separating alternation branches so they cover disjoint character sets, or restructuring the pattern so the first part matches as much of the structure as possible and the rest matches only what the first part cannot.

6. **Verify the rewrite.** Run the original matching test cases to confirm the new pattern still matches correctly. Run the pathological input and confirm it returns immediately. Check that the rewrite does not broaden the match unintentionally (add anchors if needed).

7. **Note input trust.** Record whether this pattern runs against trusted or untrusted input. If untrusted, add a length check before the regex call, and consider whether an RE2-family engine is available for your language.

---

## Produce the artifact

This is the artifact for Rung 8. Produce all three sections.

```
CATASTROPHIC BACKTRACKING AUDIT
================================

PATTERN UNDER REVIEW:
  (Original pattern goes here)

STRUCTURAL DIAGNOSIS:
  Nested quantifier found:      YES / NO
    Outer:                      (e.g. the trailing +)
    Inner:                      (e.g. the a+ inside the group)
    Overlap:                    (e.g. both can eat 'a' characters)
  Overlapping alternation:      YES / NO
    Branch A:                   (e.g. \w+)
    Branch B:                   (e.g. \d+)
    Overlap:                    (e.g. every digit matches both)

PATHOLOGICAL INPUT:
  Trigger characters:           (e.g. 30x 'a')
  Mismatch tail:                (e.g. '!')
  Full string (N=30):           aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa!
  Time to fail:                 (measured or estimated — "instant" vs. "hung")

REWRITE:
  Safe version:                 (new pattern)
  Structural fix applied:       (e.g. "collapsed outer quantifier to plain a+",
                                  "separated disjoint branches", "added atomic group")
  Possessive/atomic available:  YES (PCRE/Java) / NO (JS/Python re)
  If YES, atomic alternative:   (e.g. (?>a+)+ or a++ equivalent)

INPUT TRUST ASSESSMENT:
  Input source:                 (internal / external / user-supplied pattern)
  Length bound applied:         YES (N <= ___ chars enforced before regex) / NO
  RE2-family engine viable:     YES / NO
  Reason if NO:                 (e.g. "pattern requires backreferences", "Java, not easily replaced")

VERDICT:
  Risk before fix:              HIGH / MEDIUM / LOW
  Risk after fix:               (should be LOW or NONE)
```

---

## Pitfalls

**Pitfall 1: Testing only matching inputs.**
The tell: your test suite runs the pattern against valid email addresses, valid usernames, valid dates — and they all pass in zero milliseconds. You declare the pattern safe. The catastrophic case only appears on a long near-match that the test suite never generates.
Fix: for any pattern with nested quantifiers or overlapping alternation, add a test case that is a long run of valid-looking characters followed by an invalid trailing character. Make this a standard part of your regex review checklist.

**Pitfall 2: Assuming short patterns are safe.**
The tell: a pattern like `^(\d+\.)+\d+$` looks tiny and innocent. It is used to validate version strings like `1.2.3`. But on the input `"111111111111111111111111111111111!"` (a long run of digits with no dots and a trailing exclamation mark), the nested structure creates a polynomial or exponential blowup depending on the engine.
Fix: do not judge danger by the character count of the pattern. Judge it by structure. Even a twelve-character pattern can be catastrophic.

**Pitfall 3: Possessive quantifiers and atomic groups are unavailable in JavaScript.**
The tell: you find a catastrophic pattern in a JavaScript codebase, look up the fix, see `(?>a+)+` or `a++` as the solution, and add it. The engine silently throws a syntax error or (worse) misparses it.
Fix: In JavaScript and Python `re`, possessive quantifiers and atomic groups are not available. (Python's third-party `regex` module does support them.) In JavaScript your defenses are: rewrite to remove ambiguity, enforce a length bound, or use a library like `re2` (a Node.js binding to the RE2 engine) for patterns that must run on untrusted input.

**Pitfall 4: Trusting user-supplied patterns.**
The tell: your application has a feature where users can enter their own search expressions or filter patterns, and you compile them directly into your engine without any review. An attacker crafts a pattern with obvious catastrophic structure and submits it.
Fix: never compile and run user-supplied patterns directly on a backtracking engine in a production request path. Either switch to an RE2-family engine that guarantees linear time regardless of pattern structure, or run user patterns in an isolated worker process with a hard timeout and kill it if the timeout is exceeded.

**Pitfall 5: Missing that `.*` nesting is the same trap.**
The tell: nobody writes `(a+)+` intentionally, but many people write `(.*)+` or `(.+)*` or `(.*?)+` while trying to write a "match anything in each group" construct. Because `.*` can match any character including those around it, the same combinatorial explosion applies — and in fact can be worse because the zero-length match adds an extra dimension of choices.
Fix: if you need to repeat a "match any characters" block, use a single greedy or lazy `.*` or `.+` directly, not a quantified group containing `.*`. The nesting adds nothing semantically and everything catastrophically.

**Pitfall 6: Assuming the issue is rare because your regex "looks normal."**
The tell: the pattern was written by an experienced developer, it matches the intended inputs, it has been in production for years without incident. You consider it reviewed and safe. A ReDoS scanner flags it.
Fix: catastrophic backtracking is invisible during normal operation because normal inputs don't trigger the exhaustive backtrack. Production survival does not mean safety. Run an automated static analysis tool (there are open-source scanners) as part of your CI pipeline on any service that runs regexes against network input.

---

## Terms used

- **Backtracking:** the engine giving back already-matched characters and trying alternatives when a match attempt fails further along. Catastrophic backtracking is the exponential form of this.
- **Catastrophic backtracking:** exponential blowup in match time caused by nested or overlapping quantifiers over input that nearly matches but ultimately fails at a tail character.
- **ReDoS (Regular-expression Denial of Service):** a vulnerability where crafted input triggers catastrophic backtracking to exhaust CPU on a server processing untrusted input.
- **Nested quantifier:** a pattern structure where a quantifier wraps a group that itself contains a quantifier — e.g. `(a+)+`, `(\w+)*`. The nesting creates exponentially many ways to partition a matching sequence.
- **Overlapping alternation:** alternation branches inside a quantifier where one branch can match the same characters as another, creating the same partition ambiguity as nested quantifiers.
- **Possessive quantifier:** a quantifier such as `a++` that matches greedily and refuses to give characters back during backtracking, preventing certain catastrophic blowups. Available in PCRE, Java, and some flavors; not in standard JavaScript or Python `re`.
- **Atomic group:** `(?>...)`, a group that locks in its match once completed and cannot be backtracked into. The group-level analog of a possessive quantifier. Same flavor support as possessive quantifiers.
- **RE2-family engine:** a backtracking-free engine (e.g. Go's `regexp`, the `re2` library) guaranteeing linear-time matching by simulating all NFA states in parallel, at the cost of features like backreferences and lookbehind.
- **Regular language:** the formal class of patterns a finite-state machine can recognize. What true regular expressions — without backreferences — can match.
- **Finite-state machine:** a matcher with bounded memory and no stack. The computational model that gives RE2-family engines their linear-time guarantee.
- **Quantifier:** a token specifying repetition — `*`, `+`, `?`, `{n,m}`. The source of the combinatorial choices that backtracking must navigate.
- **Greedy:** the default quantifier behavior of matching as much as possible, then backtracking to let the overall match succeed.
- **Anchor:** a zero-width token fixing a match to a position — `^` and `$`. Trailing anchors are what force exhaustive backtracking in catastrophic validator patterns, because they require the entire string to match.
- **Flag (modifier):** a setting that changes how a whole pattern is interpreted. Not directly related to catastrophic backtracking, but `g` (global) can interact with catastrophic patterns in loops.
- **Regex engine:** the program that interprets a pattern and runs it against input. Backtracking engines (PCRE, JavaScript, Python `re`) and linear-time engines (RE2) handle ambiguous patterns very differently.
- **Flavor:** a particular engine's dialect of regex (PCRE, JavaScript, Python `re`, Go RE2, Java). Possessive quantifiers and atomic groups are flavor-dependent.
- **Validation:** using an anchored pattern (`^...$`) to confirm an entire string conforms to a required shape. The trailing `$` is what makes catastrophic patterns in validators dangerous — it forces the engine to prove no partition works.

---

## Going deeper

**Read:**
- OWASP's entry on Regular Expression Denial of Service is a brief, accurate, and well-linked treatment of the vulnerability class from a security engineering perspective. It includes real-world examples from open-source projects that shipped catastrophic patterns.
- The paper "Regular Expression Matching Can Be Simple And Fast" by Russ Cox (available on his website swtch.com) is the readable technical account of why NFA simulation guarantees linear time and why backtracking engines were chosen historically for ergonomic reasons rather than correctness reasons. It is the clearest explanation of the RE2 approach.

**Practice:**
- Take any form-field validator in a codebase you work in — email, phone number, postal code, version string — and put it through the structural audit in this lesson's workflow. Construct the pathological input and measure the time.
- If your language has both a backtracking engine and an RE2 binding available, rewrite one pattern for both and benchmark them on a pathological input of increasing length. Make the blowup visible.
- Use a static analysis tool such as `vuln-regex-detector` (open source, works on JavaScript and Python patterns) to scan a real codebase. Review every flagged pattern with the structural lens from this lesson.

**Bridge to Rung 9:** You now understand why certain pattern shapes explode. The natural question that follows is: what strings can regex match efficiently at all, independent of the catastrophic backtracking concern? The answer is the formal boundary of regular languages. Some inputs — HTML, nested parentheses, balanced tags, recursive code structure — are not catastrophic for a backtracking engine because of bad pattern design. They are fundamentally outside what any finite-state matcher can correctly recognize, even in linear time, even with perfect patterns. Rung 9 is where you learn to recognize that boundary and hand off to a real parser — keeping regex as the tokenizer it is legitimately suited to be.
