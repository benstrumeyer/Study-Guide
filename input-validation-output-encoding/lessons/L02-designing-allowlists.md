# L02 — Allowlists: Designing What's Permitted, Not What's Forbidden

## Intuition

Picture two bouncers.

The first bouncer has a list of known troublemakers — photos, names, a description of every bad outfit that's ever caused a fight. Every night, the list grows. Someone shows up in a disguise, or a new troublemaker nobody's photographed yet, or last week's troublemaker who shaved his beard — and the bouncer waves them through, because the list only knows what it's already seen. This bouncer is always one incident behind, and the list only ever gets longer, never complete.

The second bouncer has a guest list. If your name isn't on it, you don't get in — full stop, no matter how well-dressed, apologetic, or persistent you are. This bouncer never has to recognize a threat, because recognizing threats was never the job. The job is recognizing the *known-good* set, which is small, stable, and fully specified in advance. New disguises, new techniques, new attacks the bouncer has never seen before — none of it matters, because none of it was ever on the guest list to begin with.

Denylists are the first bouncer. Allowlists are the second.

Most input validation bugs are denylist bugs wearing a disguise: a regex that blocks `<script>` but not `<ScRiPt>`, a filter that strips `../` once but not when it appears twice (`....//`), a check for SQL keywords that a legitimate customer named "Andrew Selective" trips over while a real injection payload slides past because it never used the word `SELECT` at all. The denylist author is trying to enumerate an infinite, adversarial, ever-growing space of "bad." The allowlist author only has to describe a small, boring, closed space of "good" — and everything else, known or not yet invented, gets rejected by default.

This lesson is about doing that description rigorously: naming the type, the length, the range or set, and the format that "good" actually means for one specific field, and then committing to what happens the instant an input falls outside that description. Not "clean it up and continue" — reject it, on the spot, every time, and log the fact that it happened.

## What's actually happening

**Denylist validation (negative validation)** starts from an open-world assumption: everything is allowed except the specific patterns you've enumerated as dangerous. Its correctness depends entirely on the completeness of that enumeration, and the enumeration is fighting an adversary who gets to invent new bypasses after you've already shipped. Denylists don't fail occasionally — they fail *structurally*, because the set of "everything not yet on the list" is infinite and the set of things you wrote down never is.

**Allowlist validation (positive validation)** starts from a closed-world assumption: everything is rejected except the specific shape you've defined as acceptable. The defender's job shrinks from "imagine every attack" to "describe the legitimate data" — a task that's usually small enough to actually finish in an afternoon. A username field doesn't need to reject a million XSS payloads; it needs to accept lowercase letters, digits, and underscores, three to thirty characters long. Nothing else is even part of the conversation.

The same handful of bypass techniques defeats denylists over and over, across completely unrelated domains, because they all exploit the same structural gap — the denylist enumerated *strings*, but the interpreter downstream operates on *meaning*, and there's always more than one string that carries the same meaning:

| Bypass technique | What it exploits | Example |
|---|---|---|
| Case variation | Denylist match was case-sensitive | `<script>` blocked, `<ScRiPt>` passes |
| Encoding variation | Denylist checked raw bytes, decoder runs later | `../` blocked, `%2e%2e%2f` passes until URL-decoded downstream |
| Whitespace / null insertion | Denylist used a contiguous substring match | `javascript:` blocked, `java\tscript:` or `java%00script:` passes some parsers |
| Double / nested encoding | Denylist decoded once, sink decodes twice | `%252e%252e%2f` survives a single decode-then-check pass |
| Unicode homoglyph or normalization | Denylist compared code points, not canonical form | `admin` blocked, `аdmin` (Cyrillic а) passes byte-for-byte comparison |
| Synonym / equivalent construct | Denylist named one syntax, interpreter accepts several | `SELECT` blocked, `SEL`+`ECT` via string concatenation in the query layer passes |

Every row in that table is the same bug shape: the denylist reasoned about *one representation* of the dangerous thing, and the attacker supplied a *different representation with the same effect*. An allowlist sidesteps the entire table at once — it was never trying to recognize the dangerous representations, so it doesn't matter how many exist.

Every allowlist spec is built from four dimensions. Skipping any one of them leaves a gap an attacker will eventually find, even if today's test suite is green.

| Dimension | Question it answers | Example |
|---|---|---|
| **Type** | What kind of value is this, structurally? | Integer, not a string that merely looks numeric |
| **Length** | What are the min and max sizes, measured in the unit that matters (bytes, not just characters)? | 3–30 characters; ≤ 64 KB payload |
| **Range / set** | What are the specific permitted values or numeric bounds? | 1–100 for a page-size parameter; one of `{draft, published, archived}` for a status enum |
| **Format** | What internal structure must the value have? | `^[a-z0-9_]{3,30}$`; ISO-8601 date; RFC 5322-shaped (not fully validated) email |

A value that passes type, length, and range but fails format is still rejected. A value that's the right format but out of range is still rejected. All four gates have to open, or the value doesn't get through — that's what "fail closed" means in practice: the default state is *rejected*, and the validator's job is to earn a pass, not the input's job to earn a fail.

```mermaid
flowchart TD
    IN[Input] --> T{"Type OK?"}
    T -->|No| REJ[Reject]
    T -->|Yes| L{"Length OK?"}
    L -->|No| REJ
    L -->|Yes| RS{"Range / set OK?"}
    RS -->|No| REJ
    RS -->|Yes| F{"Format OK?"}
    F -->|No| REJ
    F -->|Yes| ACC[Accept]
```

*All four gates must open for the value to pass — any single failure routes to reject.*

Compare that to a denylist, which is really just an allowlist with the permitted set defined as "the complement of everything I thought to block" — a set so large and fuzzy that "defining" it is a category error. The four-dimension table doesn't even make sense applied to a denylist, because a denylist doesn't define type, length, range, or format at all. It defines a blocklist of substrings and hopes the rest of the infinite space is safe by omission. That's the tell: if you can't fill in all four columns of the table above for a field, you don't have an allowlist yet — you have a filter, and filters get bypassed by the technique catalog above, one row at a time, usually in production.

One more distinction that trips people up: **allowlist validation is not the same job as output encoding.** Validation asks "is this value well-formed and permitted to exist in my system at all?" — a yes/no gate applied once, at the trust boundary, on entry. Encoding asks "how do I neutralize this value for the specific destination it's about to be written into?" — applied every time, at every sink, tailored to that sink. A perfectly validated username (`alice_92`) still needs HTML-entity encoding before it's interpolated into a web page, still needs a parameterized query slot before it's used in SQL, still needs argv-array placement before it touches a shell. Validation narrows what can exist; encoding neutralizes what's about to be interpreted. Neither substitutes for the other — a tight allowlist upstream does not mean you can skip encoding downstream. (This split is the whole spine of the guide — see L01.)

## The workflow

Building an allowlist spec for a real field is a fixed sequence. Skipping steps is how "we validate everything" quietly becomes "we validate the happy path and hope."

1. **Name the field and enumerate every sink it reaches.** Not just the one you're looking at right now — every place downstream that reads this value (HTML render, SQL query, filesystem path, shell argument, log line, another service's API, a queued job payload). The sinks don't change what you validate on entry, but they tell you how tight the allowlist needs to be, and they double as your checklist for which sink-specific encodings still have to happen later regardless of how tight validation is.
2. **Pick the type.** Not "string" by default — the narrowest structural type the value actually is. An integer that arrives as form data is still an integer; parse it as one and let the parser's own failure be the first rejection, before any regex even runs. A date is a date, not a string matching a date-shaped pattern.
3. **Set length bounds, both ends.** A max without a min lets empty strings and pure-whitespace strings through silently. Measure in the unit that actually matters downstream — byte length for anything hitting a fixed-width column, a buffer, or a byte-oriented protocol, not character count, since combining characters and multi-byte UTF-8 sequences make the two diverge.
4. **Define the range or the permitted set.** For enums, this is a literal closed list, compared exactly, with no "starts with" or "contains" leniency. For numbers, explicit min and max. For free text, this is where you decide the character set — and the character set should be the *smallest* one that still lets legitimate users do their job, not "printable ASCII" as a lazy default.
5. **Write the format constraint.** Usually a regex, anchored at both ends (`^...$`, never a bare substring match), built from the character set in step 4, with every quantifier bounded by the length from step 3 so the regex engine can never be handed unbounded work.
6. **Decide reject vs. sanitize-and-continue — and default to reject.** Sanitizing (stripping, truncating, re-encoding) a bad input and continuing means the value that gets checked and the value that gets stored are two different values. That gap is where collision and confusion bugs live (worked example below). Reject means the caller gets an error and nothing downstream ever sees the malformed value at all. The narrow set of cases where a transform-then-continue is actually defensible share a specific shape — lossless, idempotent, and applied before the check rather than instead of it:

   | Situation | Reject, or narrow transform? | Why |
   |---|---|---|
   | Leading/trailing whitespace pasted from a UI | Trim, *then* validate the trimmed value | Lossless, idempotent (trimming twice = trimming once), and the trimmed value is what's checked *and* what's stored — no divergence |
   | Disallowed characters embedded mid-string (`adm in`, `admin<`) | Reject | Stripping is lossy and non-idempotent-in-effect: two different raw inputs can strip down to the same stored value, which is the collision bug below |
   | Mixed-case input for a case-insensitive field | Lowercase, *then* validate and store the lowercased value consistently everywhere | Defensible only if every code path — validation, storage, uniqueness check, display — agrees on the same lowercased form; a single path that compares against the original case reintroduces the bug |
   | Unicode input needing a canonical form | Canonicalize, *then* validate (see L03) | Not really "sanitizing" at all — it's picking the one representation to validate, not silently accepting a different value than what was submitted |

7. **Specify the exact rejection behavior.** What HTTP status, what error shape, what gets logged (not the raw payload verbatim into a log an attacker could poison — that's L07's territory, but don't manufacture that gap here), whether the failure message is generic ("invalid input") or field-specific enough to be useful without leaking implementation details an attacker could use to refine the next attempt.
8. **Test the spec against a bypass corpus**, not just valid examples — empty string, max-length-plus-one, null bytes, leading/trailing whitespace, mixed case, Unicode homoglyphs, doubled encoding, every row of the technique table above. If a test suite only has "good" examples, the reject path has never actually been exercised (full technique in L09).

```mermaid
flowchart TD
    S1["1. Enumerate sinks"] --> S2["2. Pick narrowest type"]
    S2 --> S3["3. Set length bounds"]
    S3 --> S4["4. Define range or set"]
    S4 --> S5["5. Write anchored format regex"]
    S5 --> S6["6. Decide reject vs sanitize<br/>(default: reject)"]
    S6 --> S7["7. Specify rejection behavior"]
    S7 --> S8["8. Test against bypass corpus"]
```

*Each step depends on the ones before it — skipping one is how "we validate" quietly becomes "we validate the happy path."*

## Produce the artifact

**Field:** `username` — the public handle chosen at signup for a SaaS product.

**Sinks it reaches:** rendered in HTML on profile pages and comment threads; used in a parameterized SQL lookup (`WHERE username = ?`); used to build a public profile URL path (`/u/{username}`); used as the base filename for an uploaded avatar (`avatars/{username}.png`); written to application logs on every login attempt.

**The spec:**

| Dimension | Rule |
|---|---|
| Type | String (not raw bytes — reject non-UTF-8 input before this check even runs) |
| Length | 3–30 characters, measured after Unicode normalization (see L03) and before any further processing |
| Range / set | ASCII lowercase `a`–`z`, digits `0`–`9`, underscore `_` — nothing else, no exceptions carved out for "just this one accented letter, users keep asking" |
| Format | `^[a-z][a-z0-9_]{2,29}$` — must start with a letter, total length 3–30, no leading digit or underscore |
| Reserved set | Case-normalized exact match against a small curated list (`admin`, `root`, `support`, `api`, `null`, `undefined`, …) checked *after* the format regex passes |

The denylist version of this same field looked like this — enumerate the bad, permit the rest by default:

```ts
// Denylist: enumerate what's dangerous, allow everything else.
function validateUsernameOld(raw: string): boolean {
  const banned = ["<script", "javascript:", "onerror=", "select ", "union ", "drop "];
  const lower = raw.toLowerCase();
  if (banned.some(bad => lower.includes(bad))) return false;
  if (raw.length > 255) return false;
  return true; // everything not explicitly matched above is accepted
}
```

Most rows of the bypass-technique table earlier in this lesson defeat this function outright — `<ScRiPt>` survives the `.toLowerCase()`-then-`.includes()` check trivially, since the lowercased comparison only catches attackers who forgot to vary case themselves. An empty string passes (no minimum length). And the false-positive direction is just as real: any legitimate username that happens to contain `union` or `drop` as a normal English substring (`reunion_87`, `raindrop99`) gets rejected for no security benefit at all. Nothing about this function describes what a username *is* — it only describes a handful of things a username *isn't*, and the space of things it isn't is infinite.

The allowlist replacement states what a username *is*, once, and stops:

```ts
const USERNAME_RE = /^[a-z][a-z0-9_]{2,29}$/;
const RESERVED = new Set(["admin", "root", "support", "api", "null", "undefined"]);

function validateUsername(raw: string): { ok: true; value: string } | { ok: false; reason: string } {
  // Reject, don't repair. No trim(), no toLowerCase()-and-continue on the caller's behalf —
  // whatever comes out of this function is byte-for-byte what the caller submitted.
  if (typeof raw !== "string") return { ok: false, reason: "invalid_type" };
  if (!USERNAME_RE.test(raw)) return { ok: false, reason: "invalid_format" };
  if (RESERVED.has(raw)) return { ok: false, reason: "reserved_username" };
  return { ok: true, value: raw };
}
```

**Rejection contract:** any failure returns HTTP 422 with a fixed, machine-readable body —

```json
{ "field": "username", "reason": "invalid_format" }
```

— never a 200 with a silently corrected value, never a partially created account, never the raw submitted string echoed back into an error message. The `reason` code, not the raw payload, is what gets written to the audit log. The regex is anchored, bounded by the same 3–30 the length rule states (so the length check and the format check can never disagree with each other), and requires nothing beyond the four ASCII character classes the product actually needs.

Notice the reserved-word set is technically a small denylist — but it's a *bounded, curated, closed enumeration of a few dozen known-important strings*, layered on top of an allowlist that has already done the structural rejection. That's a fundamentally different scale of problem than "enumerate every dangerous string an attacker might submit." Denylist logic isn't forbidden; it's just never allowed to be the perimeter.

**Bypass corpus** — the test suite that has to exist before this ships, exercising the reject path as deliberately as the accept path:

| Input | Expected outcome | Why it's in the corpus |
|---|---|---|
| `""` | reject: `invalid_format` | Below minimum length |
| `"ab"` | reject: `invalid_format` | One under minimum length |
| `"a".repeat(31)` | reject: `invalid_format` | One over maximum length |
| `"Alice_92"` | reject: `invalid_format` | Uppercase not in the character set |
| `"admin"` | reject: `reserved_username` | Passes format, fails reserved-word check |
| `"Admin"` | reject: `invalid_format` | Uppercase caught by format before reserved-word logic even runs |
| `"аdmin"` (Cyrillic а) | reject: `invalid_format` | Non-ASCII character outside the permitted set |
| `"admin "` (trailing space) | reject: `invalid_format` | Space not in the character set |
| `"_alice"` | reject: `invalid_format` | Leading underscore, not a letter |
| `"<script>a"` | reject: `invalid_format` | Confirms no keyword-denylist logic is needed at all |
| `"alice_92"` | accept | Well-formed, non-reserved, in-bounds |

The last row matters as much as the rejections — a corpus that only proves the validator rejects bad input, with no positive case, can't distinguish "correctly strict" from "rejects everything, including legitimate users."

**A second, smaller worked spec — same four dimensions, a different shape of field**, to show the pattern generalizes past free text:

**Field:** `page_size` — a query parameter on a paginated list API (`GET /orders?page_size=25`).

| Dimension | Rule |
|---|---|
| Type | Integer (parse with a strict integer parser; reject if the string contains anything but digits and an optional leading `-`) |
| Length | N/A for integers — bounded by range instead |
| Range / set | 1–100 inclusive |
| Format | No leading zeros, no `+` sign, no scientific notation, no whitespace |

The old version of this endpoint used a denylist-flavored check: `if (pageSize.includes("DROP") || pageSize.includes("--")) reject()`, on the theory that the parameter feeds into a query. It was pointless twice over — the value was never used outside a parameterized `LIMIT ?` slot, so there was nothing to inject in the first place, and the check did nothing to stop `page_size=999999999` from making the database attempt to materialize nine hundred million rows into memory (a real production incident, distinct from injection, that only a *range* check catches). Swapping to "parse as integer, clamp to 1–100 or reject" fixed both the phantom SQL concern and the real availability bug in one change.

**The concrete blocklist bugs the `username` spec replaces:**

1. **XSS-keyword denylist, wrong layer.** An earlier version rejected any username containing `<script>`, `javascript:`, or `onerror=`. It was bypassed trivially (`<ScRiPt>`, `&#x3c;script&#x3e;`) and, worse, gave the team false confidence that usernames were "XSS-safe" — so a profile-page template skipped HTML-encoding the username on render. The allowlist above makes the bypass moot: the character set never permits `<`, `>`, `"`, or `:` in the first place. But the real fix, independent of this field, is that the render template still HTML-encodes every value regardless of what validated it, because validation and encoding are different jobs (see L01, L05).
2. **SQL-keyword denylist, false positives and false security.** A prior filter rejected usernames containing `select`, `drop`, `union`, or a bare `'`. A user named `selective_andy` was locked out at signup (false positive) while the actual SQL injection defense — parameterized queries — was the thing actually preventing injection the whole time, denylist or not (see L04). The keyword filter added friction and zero security; deleting it and keeping the allowlist plus parameterization was a strict improvement.
3. **Reserved-word bypass via case and invisible characters.** The old reserved check compared `raw === "admin"` case-sensitively with no normalization. `Admin`, `ADMIN`, `admin ` (trailing space), and `аdmin` (Cyrillic а) all sailed through and let an attacker register a username that renders identically to a real admin account — an impersonation bug, not a theoretical one. The new spec closes most of this for free: the character-set constraint (`a`–`z`, `0`–`9`, `_` only) already rejects the Cyrillic homoglyph and the trailing space before the reserved-word check ever runs; only the case-folding needed to be added explicitly.
4. **Sanitize-and-continue caused a collision bug.** An earlier "friendly" version stripped disallowed characters instead of rejecting: spaces and punctuation were silently deleted so users didn't see an error. Two different people registered `admin` and `adm in` (with a space). The pre-sanitization uniqueness check saw two distinct strings and allowed both; post-sanitization storage collapsed them into the same stored value, and the second registrant silently overwrote — or effectively impersonated — the first. This is the general failure mode of sanitize-and-continue: the value that gets *checked* for uniqueness or safety and the value that gets *stored* are two different values, and any invariant you thought you were enforcing (uniqueness, length, character set) was actually enforced on a string that no longer exists by the time it's stored. Reject-on-violation eliminates the gap because there's only ever one string in play, start to finish.

```mermaid
flowchart TD
    IN1["Raw: 'admin'"] --> U1{"Uniqueness check<br/>(pre-sanitize)"}
    IN2["Raw: 'adm in'"] --> U2{"Uniqueness check<br/>(pre-sanitize)"}
    U1 -->|"distinct, passes"| SAN1["Sanitize: strip space<br/>→ 'admin'"]
    U2 -->|"distinct, passes"| SAN2["Sanitize: strip space<br/>→ 'admin'"]
    SAN1 --> STORE[("Stored value: 'admin'")]
    SAN2 --> STORE
```

*Both raw inputs pass uniqueness as distinct strings, then collapse to the same stored value — the second write silently overwrites the first.*
5. **Length-only denylist let storage and rendering diverge.** A `reject if length > 255` check with no lower bound and no character constraint let an empty string and a 200-character string of combining diacritical marks both through — visually a handful of glyphs, but hundreds of bytes, breaking a fixed-width database column and producing a rendering-height bug on profile pages. The type + length + range + format spec above closes all of it in one pass: 3–30 characters, restricted to single-byte ASCII characters, so character count and byte count never diverge.
6. **Range-blind numeric "validation."** Before the `page_size` fix above, the only check was `!isNaN(pageSize)` — a denylist-shaped check ("reject if it's definitely not a number") rather than a range-shaped one. It accepted negative numbers, zero, and nine-digit values, none of which are malicious in the injection sense but all of which are outside what the endpoint can safely handle. An allowlist frame — "the only valid values are integers 1 through 100" — makes the fix a one-line clamp instead of an ever-growing pile of special-case rejections for each new bad value discovered in production.

## Pitfalls

- **Calling a permissive allowlist "an allowlist."** Allowing "any printable ASCII character" when the field only ever needs four character classes isn't positive validation in spirit — it's a denylist of the non-printable range wearing an allowlist's name. The permitted set should be the *smallest* set that still lets every legitimate input through, not the largest set that technically excludes something.
- **Treating a curated reserved-word list as the primary defense instead of a bolt-on.** A reserved-word check is fine *on top of* a tight allowlist. It is not fine as a substitute for one — "we block `admin`, `root`, and forty other bad usernames" is not a security boundary, it's a UX nicety layered over a real one.
- **Sanitize-and-continue instead of reject.** Stripping, truncating, or auto-correcting input and proceeding means the checked value and the stored/used value diverge. That divergence is where uniqueness collisions, truncation mismatches, and confused-deputy bugs live. Default to reject; only sanitize when the transformation is provably lossless and idempotent enough that checking-then-transforming is equivalent to transforming-then-checking — which is rare enough that "just reject" is the safer default assumption.
- **Validating before canonicalizing.** Running the format regex against the raw, not-yet-normalized bytes lets encoding tricks (double URL-encoding, alternate Unicode representations of the same character, mixed decoding layers) slip a value through that *looks* fine to the regex but decodes to something else entirely downstream. Canonicalize to one form first, then validate that form (full technique in L03) — an allowlist regex applied to the wrong representation isn't a safety gap you'll notice until it's exploited.
- **An unbounded format regex becomes its own vulnerability.** Nested or overlapping quantifiers (`(a+)+b`) applied to attacker-controlled input can cause catastrophic backtracking (ReDoS) — the validator itself becomes the denial-of-service vector. Anchor the regex, bound every quantifier by the length check already defined, and avoid nested repetition against untrusted input entirely.
- **Confusing "validated" with "safe everywhere."** A value that passed the allowlist is safe to *exist* in the system. It still needs HTML encoding before an HTML sink, still needs a parameterized slot before a SQL sink, still needs argv placement before a shell sink. "It's already validated" is the sentence that precedes most output-encoding gaps — validation narrows the input space; it doesn't do the sink's job for it.
- **Enforcing the allowlist client-side only.** A JavaScript regex on a signup form is a UX affordance, not a security control. If the same check doesn't run again, identically, on the server at the trust boundary, an attacker who skips the browser skips the allowlist entirely.
- **Failing open when the validator itself errors.** If the regex engine throws, if a length check reads `undefined.length`, if a downstream normalization step times out — the default outcome must be reject, not "well, the check didn't run, so let it through." Wrap the validation call so any exception is an automatic fail, never a silent pass.
- **Range checks with an open end.** "Must be at least 1" with no upper bound looks like a range constraint but is really half a denylist — it excludes one bad direction and leaves the other wide open. The `page_size=999999999` incident above is this pitfall specifically: the check technically had a floor, just no ceiling, and an unbounded value is still an unbounded value.

## Terms used

- **Allowlist / positive validation** — define the permitted set explicitly (type, length, range, format); reject everything not in it. Closed-world, fail-closed by construction.
- **Denylist / negative validation / blocklist** — define specific known-bad patterns and permit everything else by default. Open-world; fails structurally against anything not yet enumerated.
- **Fail closed vs. fail open** — on ambiguity, error, or validator failure, the default outcome is reject (fail closed) or accept (fail open). Validation logic must fail closed.
- **Trust boundary** — the point where data crosses from a context you don't control (client, third party, another service) into one you do; the allowlist must be enforced at this point, not merely somewhere upstream of it.
- **Canonical form** — the single normalized representation an input is reduced to before validation, so equivalent-but-differently-encoded inputs can't slip past a check written for only one representation (full treatment in L03).
- **Reject vs. sanitize-and-continue** — reject stops processing on any violation and returns an error; sanitize-and-continue silently transforms the input and proceeds, creating a gap between the checked value and the used value.
- **Reserved-word set** — a small, curated, closed enumeration of specific known-important values (e.g., `admin`) checked on top of an allowlist, not a substitute for one.
- **ReDoS (Regular expression Denial of Service)** — a pathological regex pattern that causes catastrophic backtracking on crafted input, turning the validator itself into an availability bug.
- **Impersonation / squatting** — the specific harm that follows when a reserved-word or uniqueness check can be bypassed by a homoglyph, case, or collision trick, letting one identity masquerade as another.

## Going deeper

- OWASP Input Validation Cheat Sheet — the canonical reference for allowlist design patterns across field types.
- OWASP Application Security Verification Standard (ASVS), Chapter 5 (Validation, Sanitization and Encoding) — the requirements-level version of this lesson, useful as a spec-review checklist.
- `../regex/_index.md` — anchoring, bounded quantifiers, and avoiding catastrophic backtracking when writing the format constraint.
- `../owasp-top-10/_index.md` — where broken or missing input validation shows up across the Top 10 categories.
- ./L01-one-string-many-destinations.md — the validation-vs-encoding split this lesson assumes throughout.
- ./L03-canonicalize-before-validate.md — why the allowlist regex must run against a canonical form, not raw bytes.
- ./L04-parameterization-beyond-sql.md — why a tight allowlist on `username` still doesn't replace parameterized queries at the SQL sink.
- ./L05-context-aware-encoder.md — what still has to happen to a validated value at each output sink.
- ./L09-fuzzing-and-exploit-then-fix.md — building the bypass corpus referenced in the workflow's last step.
