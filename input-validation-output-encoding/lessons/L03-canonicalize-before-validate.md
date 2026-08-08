# L03 — Canonicalize Before You Validate

## Intuition

Picture airport security checking passports against a no-fly list. If ten different people can present a passport for "John Smith" — one typed in Cyrillic look-alike characters, one with the middle name URL-encoded, one where "Smith" is spelled with a Unicode ligature — and the guard compares the raw bytes on each passport against the raw bytes on the list, every single one of them sails through. The list only ever had one spelling on it. The guard needed to convert every passport to one standard representation *before* comparing, not after.

That's canonicalization. A validator makes a promise: "I checked this string and it's safe/well-formed/permitted." But a string doesn't have one representation — it has a source encoding, maybe multiple layers of escaping, maybe a choice of Unicode code points that render identically, maybe `.` and `..` segments that get resolved later by a completely different piece of code (the filesystem, the URL router, the shell). If your validator inspects the string *before* those layers get peeled off, and something downstream peels them off *after*, you validated a string that never actually existed — the attacker validated one thing and the sink consumed another.

The rule this lesson teaches: **decode and normalize first, validate what's left, and make sure nothing downstream decodes again.** Canonicalize once, at the boundary, to the exact form the sink will actually interpret — then check that form. Anything else is validating a decoy.

This is subtly different from L02's allowlist lesson, and the two are easy to conflate. L02 is about *what shape of value* you'll accept — length, charset, format. L03 is about making sure the value you're checking the shape of is the *actual* value that will be used, not a stand-in for it. A perfect allowlist regex applied to the wrong representation of a string still lets the attack through; canonicalization is what makes "the wrong representation" a solved problem instead of an open one.

## What's actually happening

There are four distinct ways a string can have more than one representation, and each defeats validation differently.

**1. Layered decoding (double-encoding).** A value can be encoded more than once, and different components in your pipeline decode different numbers of layers. Classic example: a WAF or your own regex checks the raw request for `../` and rejects it. An attacker sends `%2e%2e%2f`. The WAF's pattern doesn't match (it's looking for literal dots and slashes), so it passes. Then your web framework URL-decodes the path *once* before handing it to your file-read code, revealing `../`. If your validation ran before that framework-level decode, you validated the encoded form and the decoded form is what actually reaches the filesystem. Double-encode again (`%252e%252e%252f`) and you can slip past a filter that itself does exactly one decode-and-check pass if there's a second decode somewhere further downstream (a proxy, a legacy component, a second framework layer).

The general shape: **N** decode operations exist somewhere in the pipeline between "attacker input" and "sink." A validator that runs after *k* of those decodes only ever sees the string with *k* layers removed. Any encoding scheme the attacker applies beyond *k* layers is invisible to that validator, but very visible to the sink if the sink itself decodes further (browsers, shells, and filesystems are all promiscuous re-decoders).

```mermaid
flowchart TD
    A["Raw input: %252e%252e%252f"] --> B["Decode pass 1<br/>(validator runs here)"]
    B --> C{"Validator checks<br/>for literal ../"}
    C -->|"No match, passes"| D["Decode pass 2<br/>(framework/proxy)"]
    D --> E["Decode pass 3<br/>(sink itself)"]
    E --> F["Sink sees: ../etc/passwd"]
```

*The validator only sees one decode layer; two more happen downstream, revealing the traversal it never checked.*

Double-encoding shows up outside file paths too. A stored-XSS filter that rejects `<script>` in a form field can be bypassed with `&lt;script&gt;` if some later step (a "restore user-friendly formatting" pass, an email template renderer, a markdown-to-HTML converter) HTML-decodes the value before it reaches the browser — the filter checked the encoded form, the browser renders the decoded one.

**2. Unicode normalization and confusables.** Unicode allows the same visual/semantic character to be represented by different code point sequences. "café" can be `café` (precomposed é) or `café` (e + combining acute accent) — visually identical, byte-for-byte different, and `===` returns false. That's NFC vs. NFD normalization mismatch, and it silently breaks equality checks, uniqueness constraints, and allowlist filters that were written against one form.

Separately — and more dangerously — Unicode has **homoglyphs**: different characters that render identically or near-identically. Cyrillic а (U+0430) looks exactly like Latin a (U+0061) in most fonts. `paypal.com` typed with a Cyrillic а is a different string than the real `paypal.com`, but a human glancing at it, or a naive substring check, can't tell them apart. This is how internationalized domain name (IDN) homograph phishing works, and it's why some usernames like `аdmin` (Cyrillic а) can be registered right next to `admin` and used to impersonate it, or bypass a blocklist that only contains the ASCII spelling.

There's a third Unicode trick worth naming: **case folding and width folding**. Fullwidth characters (`Ａ` U+FF21 looks like `A`), and case-insensitive comparisons that don't account for Unicode case-folding edge cases (Turkish İ/i, German ß vs ss), can both make "the same" string compare as different, or "different" strings compare as the same, depending on which direction the bug points.

A concrete IDN example makes the stakes clear: `аpple.com` where the first letter is Cyrillic а (U+0430) is a completely distinct domain name from `apple.com`, ownable by anyone, and renders identically in most browser address bars. Browsers defend against this with punycode display heuristics (mixed-script detection), but any validator you write yourself — a "does this URL belong to an allowed partner domain" check, a "block known-phishing hosts" blocklist — that compares raw display strings instead of canonical (punycode / NFC-normalized, script-checked) forms inherits the same hole.

**3. Parser differentials.** Two components parse the "same" string differently. A load balancer's URL parser and your application's URL parser might disagree about where the path ends and the query string begins, or how to handle a semicolon, a null byte, or a malformed percent-encoding (`%zz`). The load balancer's WAF validates against its parse; your app acts on its own, different parse. This is a broader version of the double-decoding problem — it's not always about *how many* times something is decoded, but about two parsers implementing slightly different grammars for the same input and disagreeing on the result. SSRF filters get bypassed this way constantly: the filter's URL parser sees `http://example.com@evil.com` and extracts host `example.com`; the HTTP client that actually makes the request extracts host `evil.com` (userinfo vs. host confusion). Same string, two "correct" parses, two different answers.

A concrete parser-differential example, in code, on the SSRF-filter shape mentioned above:

```js
// The filter: "extract the hostname, block internal ranges"
function isSafeUrl(urlString) {
  const parsed = new URL(urlString);
  return !isPrivateOrLoopback(parsed.hostname); // checks 127.0.0.1, 10.*, 169.254.169.254, etc.
}

// Elsewhere, a *different* HTTP client library fetches the URL:
// axios/got/undici each has its own historical quirks in how it resolves
// userinfo (`user@host`), IPv4-in-decimal (`2130706433` == 127.0.0.1),
// or IPv6-mapped-IPv4 (`::ffff:127.0.0.1`) — none of which `new URL()`'s
// hostname extraction and the fetch library's connection logic are
// guaranteed to agree on for every edge case and every library version.
```

`isSafeUrl('http://2130706433/')` — the decimal form of `127.0.0.1` — will pass a hostname check written against dotted-quad or symbolic loopback patterns, because `parsed.hostname` returns the string `"2130706433"` verbatim; but the OS resolver and most HTTP clients still connect to `127.0.0.1`. This is the same "validator and sink disagree on meaning" shape as the path-traversal case, just at the DNS/IP-literal layer instead of the filesystem layer — the fix is the same discipline: resolve to a canonical IP address (`dns.lookup` or equivalent) *before* checking it against the private-range blocklist, using the exact resolution path the fetch call will use.

```mermaid
sequenceDiagram
    participant Attacker
    participant Filter as isSafeUrl filter
    participant Client as HTTP client
    Attacker->>Filter: http://2130706433/
    Filter->>Filter: parse hostname as "2130706433"
    Filter-->>Attacker: allowed, not a known loopback string
    Attacker->>Client: fetch(http://2130706433/)
    Client->>Client: resolve host to 127.0.0.1
    Client-->>Attacker: connects to loopback
```

*The filter and the HTTP client each parse the same URL correctly by their own rules, and land on different hosts.*

**4. Path and structural resolution.** `.` and `..` segments, symlinks, and mixed separators (`\` vs `/` on Windows, or a mix accepted by a lenient parser) all mean a path string doesn't tell you what file it resolves to until something walks it. `/var/uploads/../../etc/passwd` is a string with `uploads` in it — a naive substring check for allowed prefixes can pass it — but it doesn't *resolve* to anywhere under `/var/uploads`. A validator that checks the string form without resolving to a canonical absolute path is checking the wrong thing entirely.

**The common thread in all four:** the validator and the sink must agree on what the string *means*, not just what bytes it contains. If they can disagree, an attacker's whole job is to find an input where the validator's meaning and the sink's meaning diverge.

These aren't hypothetical — each shape has a well-known named instance worth recognizing when you see its pattern again: **IIS's Unicode/double-decode directory traversal (2000)** let `%c0%af`-style overlong UTF-8 sequences slip past a `../` filter, the exact overlong-encoding shape in payload #2 below. **PHP's null-byte injection (pre-5.3.4)** let `file.php%00.jpg` truncate a filename check while the underlying C string functions stopped at the null byte, a decode/truncation mismatch between the validator's view of the string and the OS call's view of it. **Punycode/IDN homograph phishing** is the domain-level instance of the Unicode confusables problem, serious enough that browsers ship dedicated mixed-script detection just to compensate for it. **HTTP request smuggling** (CL.TE/TE.CL discrepancies between a front-end proxy and a back-end server) is the parser-differential problem at the protocol-framing level rather than the string level — two components disagreeing about where one request ends and the next begins. Recognizing "this is the canonicalization problem again, just at a new layer" is most of the battle; the fix pattern is always decode/normalize/resolve once, in one place, before deciding anything.

## The workflow

The fix is always the same shape, applied at whichever boundary the sink actually lives behind:

1. **Identify every decode/parse step between the raw input and the sink.** Percent-decoding, base64, HTML-entity decoding, URL parsing, Unicode normalization, path resolution — list them in the order they actually happen in your real pipeline (not the order you assume). This usually requires reading the framework/library source, not guessing.

2. **Collapse decoding to the fewest number of stages possible, and do it all in one place, before validation.** If your framework auto-decodes the URL path once, don't decode it again yourself — validate the framework's decoded value. If you're handling raw bytes yourself, decode exactly the layers the sink will decode, no more, no less, and do it in a single pass right before the check.

3. **Normalize Unicode to a fixed form (usually NFC) before any comparison, storage, or validation.** Every language has a standard library call for this (Python `unicodedata.normalize('NFC', s)`, JS `s.normalize('NFC')`, Java `java.text.Normalizer`). Apply it once, at ingestion, before the value touches an allowlist, a uniqueness check, or a display decision.

4. **Resolve paths to their canonical absolute form before checking containment.** Don't regex for `..` — resolve the path (`os.path.realpath`, `Path.resolve()`, `path.resolve()`) and then check that the resolved absolute path starts with the resolved absolute allowed directory (with a trailing separator, to avoid `/var/uploads-evil` passing a naive `startswith('/var/uploads')` check).

5. **Validate the canonical form, and only the canonical form.** Once decoded and normalized, run the allowlist/format check from L02. This is the step everyone already does — the bug is almost never "we forgot to validate," it's "we validated before canonicalizing."

6. **Make re-decoding impossible downstream.** The sink should receive the already-canonical value and must not itself apply another decode pass that could reintroduce a mismatch. If the sink is a shell, use argv-array execution (L06) so there's no decode/parse step left to attack at all. If the sink is a filesystem, use the resolved path plus a containment check, not the original string.

The order is non-negotiable: **decode/normalize/resolve → validate → use.** Any validator that runs before full canonicalization is checking a string the rest of the system doesn't agree with.

```mermaid
flowchart TD
    A["Raw input"] --> B["1. Identify every decode/parse step"]
    B --> C["2. Collapse decoding to one pass"]
    C --> D["3. Normalize Unicode (NFC)"]
    D --> E["4. Resolve paths to canonical absolute form"]
    E --> F["5. Validate the canonical form"]
    F --> G["6. Use canonical value, no further decoding"]
```

*Decode, normalize, and resolve happen once, in order, before the validator ever runs.*

A quick reference for which canonicalization operation applies to which class of input:

| Input touches... | Canonicalize with | Then validate |
|---|---|---|
| A filesystem path | `path.resolve()` / `os.path.realpath()` | Resolved path starts with resolved root dir + separator |
| A URL used for SSRF-sensitive fetches | Parse with the *same* library the HTTP client uses, resolve host after userinfo/IDN handling | Host against an allowlist of resolved hosts, not the raw string |
| Text compared/stored for identity (usernames, emails, dedup keys) | Unicode `normalize('NFC')` (or NFKC if compatibility folding is required) | Allowlist charset check on the normalized form |
| Text that could contain mixed scripts (domains, display names) | Normalize, then run a mixed-script / confusables detector (e.g., Unicode's own `Restricted` script tables, ICU spoof-check) | Reject or flag mixed-script identifiers that mix Latin with Cyrillic/Greek lookalikes |
| Query-string or form values before a downstream decode | Decode exactly once, matching the framework's own decode pass — verify by reading the framework source, not assumption | Standard allowlist check (L02) on the single-decoded value |
| Data destined for a shell or subprocess | N/A — no decoding needed if you never invoke a shell (see L06) | Argv-array execution sidesteps canonicalization entirely for this sink |

This table is a starting point, not a substitute for step 1 above — always trace your *own* pipeline's actual decode/parse order before trusting a generic mapping like this.

The exact library call differs by language, but the two operations (Unicode normalize, path resolve) exist everywhere — know your stack's version:

| Language | Unicode normalize | Canonical path resolve |
|---|---|---|
| Node/JS | `str.normalize('NFC')` | `path.resolve()` / `fs.realpathSync()` |
| Python | `unicodedata.normalize('NFC', s)` | `os.path.realpath()` / `Path.resolve(strict=True)` |
| Java | `java.text.Normalizer.normalize(s, Form.NFC)` | `Path.toRealPath()` (throws if the target doesn't exist — often preferable) |
| Go | `golang.org/x/text/unicode/norm` (`norm.NFC.String(s)`) | `filepath.Abs()` + `filepath.EvalSymlinks()` |
| C#/.NET | `s.Normalize(NormalizationForm.FormC)` | `Path.GetFullPath()` |

Note the Java and Go path calls that resolve symlinks (`toRealPath`, `EvalSymlinks`) are strictly safer against the TOCTOU-adjacent symlink-swap risk than a resolve that only collapses `..` segments textually — prefer the symlink-resolving variant whenever the target path is expected to exist at validation time.

## Produce the artifact

**The artifact: pick one validator you already have (or one you can inspect in an open-source project) and build a bypass catalog — five payloads that currently slip past it — plus the canonicalize-then-validate fix for each.**

Here's a worked example against a realistic (and common) validator: a Node/Express file-download endpoint that blocks path traversal with a regex.

```js
// The validator under test — looks reasonable, is not.
function isSafeFilename(name) {
  // "reject anything with dot-dot or a slash"
  return !/\.\.|\//.test(name);
}

app.get('/download', (req, res) => {
  const name = req.query.file;
  if (!isSafeFilename(name)) return res.status(400).send('bad filename');
  res.sendFile(path.join('/var/app/uploads', name));
});
```

Bypass catalog:

| # | Payload (`?file=`) | Why it slips past `isSafeFilename` | What actually reaches the sink |
|---|---|---|---|
| 1 | `%2e%2e%2fetc%2fpasswd` | Regex checks for literal `.` and `/`; Express's query-string parser URL-decodes `%2e`→`.` and `%2f`→`/` *after* validation runs on the raw query value in some routing setups — or, if validation runs post-decode already, use payload 2. | `../etc/passwd` handed to `path.join`, escaping `/var/app/uploads` |
| 2 | `..%c0%af..%c0%afetc%c0%afpasswd` | Overlong UTF-8 encoding of `/` (`%c0%af` is an invalid, non-shortest-form encoding some decoders normalize anyway); regex never matches this byte sequence as `/` | Depending on decoder leniency, resolves to `/` — traversal |
| 3 | `....//....//etc/passwd` | Regex matches `..` and rejects — but a naive *string-replace* "sanitizer" (`name.replace('../', '')`) run once, not the regex above, would strip the inner `../` and leave `../` behind. Shown here to catalog the sibling mistake: single-pass strip-not-loop on a self-referential pattern. | `../etc/passwd` after one strip pass |
| 4 | `․․/etc/passwd` (U+2024 "ONE DOT LEADER", visually a dot) or NFKC-normalizable variants | Regex looks for U+002E `.`; several Unicode "dot-like" and fullwidth code points normalize to `.` under NFKC but aren't matched by a literal `.` regex | If any downstream layer NFKC-normalizes (a search index, a display layer, a copy-paste into another field), it becomes `../etc/passwd` |
| 5 | `..\/..\/etc\/passwd` on a codepath that also runs on Windows, or `..\..\etc\passwd` | Regex only checks `/`, not `\`; `path.join` and the OS both treat backslash as a separator on Windows | `..\..\etc\passwd` resolves outside `/var/app/uploads` on a Windows deployment |

The canonicalize-then-validate fix, replacing the whole function:

```js
const path = require('path');

const UPLOAD_ROOT = path.resolve('/var/app/uploads');

function resolveSafePath(name) {
  // 1. Reject structural garbage up front (null bytes never belong in a filename).
  if (typeof name !== 'string' || name.includes('\0')) return null;

  // 2. Canonicalize: resolve against the root, collapsing all '..', '.',
  //    repeated separators, and (on POSIX) symlinks in one deterministic step.
  const resolved = path.resolve(UPLOAD_ROOT, name);

  // 3. Validate the CANONICAL form: must be inside the root, with a trailing
  //    separator check so '/var/app/uploads-evil' can't pass a bare startsWith.
  const rootWithSep = UPLOAD_ROOT + path.sep;
  if (resolved !== UPLOAD_ROOT && !resolved.startsWith(rootWithSep)) return null;

  return resolved;
}

app.get('/download', (req, res) => {
  const safePath = resolveSafePath(req.query.file);
  if (!safePath) return res.status(400).send('bad filename');
  res.sendFile(safePath); // sendFile receives the already-resolved absolute path
});
```

Why this closes all five: `path.resolve` fully resolves dot-segments and separators in one canonical pass regardless of how they were spelled (`../`, `..\`, mixed) — there's no regex to fool with alternate spellings. It doesn't care about `%2e`-style encoding because by the time this function runs, Express has already fully URL-decoded the query value exactly once (the only decode step in this pipeline), and there's no second decode anywhere downstream to attack. The containment check compares two canonical absolute paths, not raw strings, so overlong-UTF-8 or Unicode dot-leader tricks that never got normalized into a real `.` are structurally irrelevant — `path.resolve` treats them as opaque filename characters, not separators, and the result still can't escape the root because it's checked *after* resolution.

For a Unicode-comparison validator (usernames, domain names, email local-parts), the equivalent fix is:

```js
function canonicalize(s) {
  return s.normalize('NFC'); // or NFKC if you need compatibility folding, e.g. fullwidth->ASCII
}

const existing = new Set(users.map(u => canonicalize(u.username)));
if (existing.has(canonicalize(candidateUsername))) {
  // real collision, including "café" spelled two different ways
}
```

Deliver the catalog as a table (payload → why it bypasses → canonical form → fix), matching the pattern above, against whichever real validator you're auditing.

Lock the catalog in as a permanent regression test, not a one-time finding — every payload that bypassed the old validator should become an assertion that it's rejected (or safely contained) by the new one, forever:

```js
describe('resolveSafePath bypass catalog (L03)', () => {
  const bypasses = [
    '%2e%2e%2fetc%2fpasswd',
    '..%c0%af..%c0%afetc%c0%afpasswd',
    '....//....//etc/passwd',
    '․․/etc/passwd',
    '..\\..\\etc\\passwd',
  ];

  test.each(bypasses)('rejects or contains: %s', (payload) => {
    const result = resolveSafePath(decodeURIComponent(payload));
    if (result !== null) {
      expect(result.startsWith(UPLOAD_ROOT + path.sep)).toBe(true);
    }
  });
});
```

This is the seed of the exploit-then-fix regression suite that L09 formalizes — the point isn't just to fix the five payloads found today, it's to guarantee nobody reintroduces the old (pre-canonicalization) validator six months from now without a test failing immediately.

## Pitfalls

- **Normalizing after validating instead of before.** If you validate the raw string and *then* call `.normalize()` or decode it "for storage," you've just re-introduced the exact gap you were trying to close — the validated string and the stored/used string are no longer the same string.
- **Decoding in a loop "to be safe."** `while (decodeURIComponent(s) !== s) s = decodeURIComponent(s);` sounds thorough but now you've made your validator accept payloads with more encoding layers than the real sink will ever decode, which just moves the parser-differential problem rather than closing it. Decode exactly as many layers as the sink decodes — no more, no less. Matching, not maximizing.
- **Regex-based blocklisting of `../` without resolving the path.** Blocklists for traversal are a recurring failure because there are too many equivalent spellings (encoding, case, separator, Unicode) to enumerate — this is L02's allowlist argument applied to structure: resolve-and-contain, don't pattern-match-and-reject.
- **Assuming NFC is "the" canonical form for security purposes.** NFC is right for most text-equality use cases, but some systems (older Windows APIs, some search engines) canonicalize with NFKC, which also folds compatibility variants (fullwidth ASCII, ligatures, superscripts) into their base form — meaning a string that looks safe under NFC comparison can still normalize into something dangerous under NFKC somewhere else in the pipeline. Know which normalization form every component in your chain actually uses.
- **Trusting a WAF or reverse proxy's decode-and-check as sufficient.** A WAF one hop upstream almost never decodes exactly as many layers as your application framework, your database driver, and your OS shell will collectively decode further downstream. It's a compensating control (see L08), not a substitute for canonicalizing at the point closest to the sink.
- **Comparing display strings instead of canonical strings for security decisions.** Domain allowlists, username uniqueness, and "does this match a known-bad string" checks must run on the NFC/NFKC-normalized, fully-decoded form — never on what a user or admin visually sees in a UI, because homoglyphs make visual identity worthless as a security signal.
- **Forgetting that canonicalization can be a decode *and* an encode problem simultaneously.** A value can need decoding before validation (input side) and a completely different, context-specific encoding before it's emitted to a sink (output side, L05) — canonicalizing doesn't replace output encoding, it's a precondition that happens earlier in the pipeline.
- **Canonicalizing with a library call that itself has a known CVE history.** Path resolution and Unicode normalization routines are not exempt from bugs — some `realpath` implementations have had symlink-loop or TOCTOU (time-of-check-to-time-of-use) issues, and some early Unicode normalization libraries had non-idempotent or locale-dependent behavior. Pin versions, patch them like any other security-relevant dependency, and don't assume "we call the standard library function" is itself the finish line.
- **Treating "we lowercase it" as normalization.** Case-folding alone doesn't touch Unicode composition, homoglyphs, or encoding layers — it's a separate, narrower operation that people often reach for reflexively and mistake for having "handled" canonicalization.
- **Re-validating after canonicalizing a second time somewhere else in the codebase, using different logic.** If the login form canonicalizes and validates usernames one way and the admin-invite form does it another way, you now have two sources of truth that can disagree on the same identifier — centralize canonicalization into one shared function per input class (this is where L10's platform-level thinking starts to matter even at small scale).

## Terms used

- **Canonicalization** — converting an input to the single, standard representation that the system will actually treat it as, before making any decision about it.
- **Normalization (Unicode)** — a specific case of canonicalization: converting Unicode text to one of the standard forms (NFC, NFD, NFKC, NFKD) so that visually/semantically equivalent code point sequences compare equal.
- **NFC / NFD / NFKC / NFKD** — the four Unicode normalization forms; NFC composes characters + combining marks into precomposed code points, NFD decomposes them, the "K" variants additionally fold compatibility characters (fullwidth, ligatures) into their base equivalents.
- **Double-encoding** — applying an encoding scheme (e.g., percent-encoding) more than once, so a filter that decodes only once fails to see the fully-decoded, dangerous value.
- **Parser differential** — two components that parse the same input string according to slightly different grammars, producing two different "correct" interpretations that an attacker can exploit by targeting the gap between them.
- **Homoglyph / confusable** — a character that is visually indistinguishable (or nearly so) from a different character, used to impersonate identifiers (domains, usernames) that pass naive string checks.
- **Dot-segment / path traversal** — `.` (current directory) and `..` (parent directory) path segments that, when not resolved before a containment check, let an input escape an intended directory boundary.
- **Canonical path** — the fully-resolved absolute filesystem path with all `.`/`..` segments, redundant separators, and (optionally) symlinks resolved, used as the only safe basis for containment checks.
- **Overlong encoding** — a non-shortest-form UTF-8 byte sequence that encodes a character using more bytes than required (e.g., `%c0%af` for `/`); technically invalid UTF-8 but historically accepted by lenient decoders, making it a classic filter-bypass vector.
- **Punycode** — the ASCII-compatible encoding (`xn--...`) browsers use internally to represent internationalized domain names; the display-vs-punycode gap is where homograph phishing lives.
- **Confusables / spoof-check** — Unicode Technical Standard #39 defines a table of characters that are visually confusable with each other across scripts; a "confusables detector" flags mixed-script identifiers that combine, say, Latin and Cyrillic in a way real-world usage never would.
- **TOCTOU (time-of-check-to-time-of-use)** — a race condition where a canonicalized/validated value (e.g., a resolved path) can change between the moment it's checked and the moment it's used, most relevant when paths cross symlinks that can be swapped mid-request.
- **Request smuggling** — a parser-differential attack where a front-end proxy and back-end server disagree about the boundary between one HTTP request and the next, letting an attacker's request body be reinterpreted as the start of a second, injected request.

## Going deeper

- The path-resolution half of this lesson is the direct prerequisite for **L06 (The Shell and the Filesystem: Argv Arrays and Path Containment)** — canonicalize-then-contain is the technique; L06 covers the full sink-side hardening including why shell invocation must be avoided entirely.
- The Unicode-normalization half feeds directly into **L05 (Building a Context-Aware Encoder)** — a string must be canonicalized on the way in before you can correctly decide, on the way out, which context-specific encoding it needs.
- **L02 (Designing Allowlists)** is the validation step this lesson is a precondition for — canonicalize first, then apply the allowlist; skipping canonicalization is why "we already have an allowlist" so often turns out not to hold.
- **L09 (Fuzzing and Exploit-Then-Fix Tests)** is how you prove a canonicalization fix actually closed the gap — the bypass catalog produced by this lesson's artifact is exactly the seed corpus a regression suite should assert against forever.
- For the parser-differential class specifically, the web-security literature on **HTTP request smuggling** and **SSRF via URL-parser confusion** are the canonical deep-dives — both are large-scale, real-world instances of "two components disagree about what a string means," at the protocol level rather than the string level.
- The existing corpus's **regex** guide is relevant background for why blocklist-style traversal regexes are fragile in general — the same combinatorial-enumeration problem shows up here applied specifically to encoding and path structure.
- The existing corpus's **owasp-top-10** guide maps this lesson primarily to **Injection** (A03) and **Identification and Authentication Failures** (A07, via homoglyph username collisions) — worth reading side by side to see canonicalization's blast radius across categories.
- The existing corpus's **threat-modeling** guide is the right place to formalize "where are the decode boundaries in this system" as a diagram exercise — draw every component that touches the input on its way to the sink and annotate which ones decode, before writing a single validator.
- Unicode Technical Standard #39 (Unicode Security Mechanisms) is the primary source for confusables detection and restricted-script rules if you need to build or evaluate a homoglyph defense beyond "normalize and hope."
- The existing corpus's **express** and **nodejs** guides are useful companions for pinning down exactly where in a real request pipeline (router, body-parser, static-file middleware) each decode pass actually happens — the workflow in this lesson only works if step 1 is done against your real framework's source, not a mental model of it.
