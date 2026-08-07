# Homoglyphs and Text Security

> Text isn't just data to render — it's an attack surface. This lesson threat-models the string itself: characters that lie about what they are, and the policies that stop them.

**Tier:** 10/10 - Text Security Architect | **Lesson handle:** `homoglyphs-and-text-security`

## Intuition

You've spent nine lessons learning that "the same text" can be many different byte sequences. This last lesson flips the threat model: attackers exploit the reverse — **different text that looks like the same thing**.

Think of counterfeit currency. A forged bill works not because it *is* legal tender but because it *reads* as legal tender to a human glancing at it. The eye does the authentication, and the eye is coarse. Unicode gives an attacker a printing press with tens of thousands of glyphs, many of which render as pixel-perfect twins of the letters your users trust. A Cyrillic "а" (U+0430) and a Latin "a" (U+0061) are different code points, sort differently, hash differently — and are indistinguishable in almost every font.

So the security question is never "what does this string look like?" It's "what does this string look like *to the human*, and does that match what the machine will *do* with it?" Every text-security bug lives in the gap between those two.

## What's actually happening

Three distinct attack families exploit that gap. They share a root cause but need different defenses.

### 1. Homoglyph / confusable spoofing

A **homoglyph** is a character that renders identically (or near-identically) to another. A **confusable** is Unicode's formal term for the same idea, defined in **UTS #39 (Unicode Security Mechanisms)**.

The classic targets:

| Latin (trusted) | Confusable | Code point | Script |
|---|---|---|---|
| `a` U+0061 | `а` | U+0430 | Cyrillic |
| `e` U+0065 | `е` | U+0435 | Cyrillic |
| `o` U+006F | `о` | U+043E | Cyrillic |
| `l` U+006C | `Ι` | U+0399 | Greek capital iota |
| `l` U+006C | `1` | U+0031 | ASCII digit one |
| `rn` (r+n) | `m` | — | multi-char shape collision |

That last row matters: confusability isn't one-to-one. `rn` at small sizes reads as `m`, so `rnicrosoft.com` can pass for `microsoft.com` with zero non-ASCII characters. Confusability is about *rendered shape*, not code-point count.

**The skeleton algorithm.** UTS #39 defines a `confusable` mapping and a derived **skeleton** function. The skeleton of a string replaces each character (or sequence) with a canonical representative of its confusability class. Two strings are "confusable" if `skeleton(A) == skeleton(B)`. This is your detection primitive: you don't compare against a blocklist of known-bad strings, you compute the skeleton of the untrusted string and check whether it collides with the skeleton of something you protect (a brand name, an existing username, a domain).

> **Common misconception:** "I'll just strip non-ASCII and I'm safe." No. Confusables exist *within* ASCII (`l`/`1`/`I`, `0`/`O`, `rn`/`m`), and stripping non-ASCII destroys legitimate names — José, Müller, 北京 — turning an internationalization feature into a bug. The skeleton algorithm exists precisely because "just use ASCII" is both insufficient and unacceptable.

### 2. IDN homograph attacks (spoofed domains)

Domain names were ASCII-only until **Internationalized Domain Names (IDN)** allowed Unicode. Since DNS itself stays ASCII, Unicode labels are encoded to **Punycode** (RFC 3492) with an `xn--` prefix. `bücher.de` becomes `xn--bcher-kva.de`.

The attack: register `аpple.com` where the first letter is Cyrillic U+0430. It's a *different domain* from `apple.com` at the byte level, resolves to *your* server, but renders identically in the address bar. This is the **IDN homograph attack**.

```mermaid
flowchart TD
    A["User sees 'apple.com' in address bar"] --> B{"Is any label all-one-script<br/>or an allowed mix?"}
    B -->|"Yes: pure Latin"| C["Render as Unicode ✓"]
    B -->|"No: mixed Latin+Cyrillic"| D["Render as Punycode<br/>xn--pple-43d.com ⚠"]
    D --> E["User sees the gibberish,<br/>gets suspicious"]
    C --> F["User trusts it"]
```

**Browsers show Punycode when a label mixes scripts suspiciously, defeating the visual spoof.**

The defense browsers converged on is a **script-mixing policy**, drawn from UTS #39 and the IDNA processing rules in **UTS #46**: display a label as Unicode only if it passes restriction checks (roughly: single-script, or one of a small set of allowed combinations like Latin+Han+Hiragana for Japanese). Otherwise show the raw `xn--` Punycode so the spoof becomes visible gibberish. Registries add their own defense by refusing to register labels that mix scripts within one label.

### 3. Trojan Source (bidi override attacks)

This one targets *source code review*, not end users. Disclosed in 2021 as **CVE-2021-42574** by Nicholas Boucher and Ross Anderson at Cambridge, under the name **"Trojan Source."**

Unicode has **bidirectional (bidi) control characters** for legitimately mixing left-to-right (Latin) and right-to-left (Arabic, Hebrew) text. Among them:

- `RLO` U+202E — Right-to-Left Override
- `LRO` U+202D — Left-to-Right Override
- `PDF` U+202C — Pop Directional Formatting
- `RLI`/`LRI`/`PDI` U+2066–2069 — isolates

These characters reorder how text is *displayed* without changing its logical byte order. A compiler reads logical order; a human reads display order. Insert bidi overrides inside comments or string literals and you can make code that *executes* one way but *displays* another — for example, a line that a reviewer reads as a harmless comment but that the compiler sees as live code, or an `if (accessLevel != "user")` that renders as if the condition were reversed. The reviewer approves what they see; the machine runs what's really there.

```mermaid
sequenceDiagram
    participant Dev as Attacker
    participant Src as Source file (bytes)
    participant Rev as Reviewer's eyes
    participant Cmp as Compiler
    Dev->>Src: Inserts U+202E and crafted text
    Src->>Rev: Editor applies bidi → benign-looking display
    Src->>Cmp: Reads logical byte order → malicious logic
    Rev-->>Dev: "LGTM" (approves display)
    Cmp-->>Dev: Ships the real logic
    Note over Rev,Cmp: Same bytes, two different meanings
```

**Trojan Source works because the reviewer authenticates the display and the compiler executes the bytes — and bidi overrides split the two apart.**

The defense is blunt and effective: **ban bidi control characters (and other invisible formatting) in source code** unless explicitly justified, and make your linter/CI fail on their presence. Related invisibles to watch: zero-width space U+200B, zero-width non-joiner/joiner U+200C/U+200D (legitimate in emoji and some scripts, suspicious in identifiers), and the invisible-mathematical operators.

### The unifying frame

All three attacks are **identity confusion**: an attacker makes string X pass as string Y for some authenticator (a human eye, a naive string compare, a code reviewer). Defense is always the same two moves — **normalize to a canonical form**, then **compare or restrict on that canonical form** — plus **make the invisible visible** at trust boundaries.

## The workflow (copy this)

When you own a system that accepts identifiers from untrusted sources (usernames, display names, domains, package names, filenames, source code), set policy at each boundary:

1. **Classify the field.** Is this a *machine identifier* (must be unique, compared, routed on) or *human display text* (shown, never authenticated on)? The rules differ sharply.

2. **For machine identifiers, define an allowed profile.** Start from **UTS #39's identifier profile** and **UAX #31 (identifier syntax)**. Decide: which scripts, whether mixing is allowed, whether digits/punctuation are allowed. Reject anything outside the profile at input time with a clear error — don't silently mangle it.

3. **Normalize before storing or comparing.** Apply NFC (Lesson 6) as the baseline. For case-insensitive identifiers, apply Unicode case folding (Lesson 7), not naive `toLowerCase()`.

4. **Compute the confusable skeleton and check for collisions.** Before accepting a new identifier, compute `skeleton(candidate)` and query whether it collides with the skeleton of any existing identifier or any protected name. Collision → reject or flag for review. This is how you stop `аpple` (Cyrillic) from registering next to `apple`.

5. **Strip or reject invisible controls.** Bidi overrides, zero-width characters, and other default-ignorable code points have no place in identifiers. In source code, fail CI on them.

6. **At the display boundary, decide render-as-Unicode vs render-as-escape.** Follow the browser precedent: single-script or trusted-mix renders natively; suspicious mixes render as Punycode/escaped/highlighted. Never render untrusted mixed-script text as if it were trusted.

7. **Log the raw bytes, not the rendering.** Your audit trail must record what the machine saw (code points / hex), because the rendering is exactly what the attacker controlled.

```mermaid
flowchart TD
    IN["Untrusted identifier"] --> P{"In allowed<br/>script/char profile?<br/>(UAX #31 + UTS #39)"}
    P -->|No| REJ["Reject with clear error"]
    P -->|Yes| N["Normalize: NFC + case fold"]
    N --> INV{"Contains invisible /<br/>bidi controls?"}
    INV -->|Yes| REJ
    INV -->|No| SK["Compute confusable skeleton"]
    SK --> COL{"Skeleton collides with<br/>existing / protected name?"}
    COL -->|Yes| FLAG["Reject or route to review"]
    COL -->|No| OK["Accept + store raw + skeleton"]
```

**The pipeline is a funnel: profile check, then normalize, then invisibility check, then skeleton-collision check — reject early, store both the raw form and its skeleton.**

## Produce the artifact

Build a **confusable-collision detector** and run it against a real username table. Language-agnostic; here's the shape in JavaScript using the `unicode-confusables` / built-in Intl where available, but the logic is what matters:

```js
// Minimal skeleton: NFC-normalize, map each char through the
// UTS #39 confusables table to its prototype, then NFC again.
// (Load the official confusables.txt from unicode.org for the real map.)
function skeleton(s, confusablesMap) {
  const nfc = s.normalize("NFC");
  let out = "";
  for (const ch of nfc) {                 // iterate code points, not units
    out += confusablesMap.get(ch) ?? ch;  // map to prototype or keep
  }
  return out.normalize("NFC");
}

function findCollisions(names, confusablesMap) {
  const bySkeleton = new Map();
  const collisions = [];
  for (const name of names) {
    const sk = skeleton(name, confusablesMap);
    if (bySkeleton.has(sk)) {
      collisions.push([bySkeleton.get(sk), name, sk]);
    } else {
      bySkeleton.set(sk, name);
    }
  }
  return collisions;
}
```

Your artifact is complete when you can feed it a list containing `paypal`, `pаypal` (Cyrillic а), `paypa1` (digit one), and `rnicrosoft`/`microsoft`, and it reports every colliding pair with the shared skeleton. Then write the one-paragraph **policy note** that must accompany it: which fields it guards, what happens on collision (hard reject vs human review), and why you log raw code points. If you can produce the detector *and* the policy note, you've proven the Text Security Architect rung — you can threaten-model text and set system-wide policy, not just decode it.

## Pitfalls

- **Blocklisting known-bad strings instead of computing skeletons.** The attacker space is combinatorially huge; you cannot enumerate it. Detect structurally (skeleton collision), never by list.
- **Normalizing for display but comparing raw** (or vice versa). Pick one canonical form and use it for *both* storage and comparison. Mismatched normalization is itself a bypass: an attacker submits a form your comparison misses but your renderer collapses.
- **Using `toLowerCase()` for case-insensitive identity.** It's locale-dependent and not the same as Unicode case folding (the Turkish dotless-i trap from Lesson 7 bites here). Use case folding.
- **Stripping all non-ASCII as a "fix."** Breaks legitimate international names and lulls you into false safety while ASCII-only confusables (`l`/`1`, `rn`/`m`) sail through.
- **Treating NFKC as a security control on its own.** Compatibility normalization folds *some* confusables (e.g. fullwidth forms) but is not the confusables table and misses cross-script twins. NFKC is a helper, not the detector.
- **Forgetting the display boundary.** You can validate perfectly on input and still phish users if your UI renders untrusted mixed-script text natively. Render-decision is a separate control from input validation.
- **Letting bidi/zero-width controls into source, logs, or terminals.** Trojan Source generalizes: any place a human reviews text a machine will act on is vulnerable. Lint source; sanitize log rendering.

## Terms used

- **Homoglyph / confusable** — characters that render identically or near-identically; "confusable" is the formal Unicode term (UTS #39).
- **Skeleton** — canonical representative of a string's confusability class; two strings are confusable iff their skeletons are equal.
- **IDN (Internationalized Domain Name)** — a domain name containing non-ASCII characters.
- **Punycode** — the ASCII encoding of a Unicode domain label, prefixed `xn--` (RFC 3492).
- **IDN homograph attack** — registering a look-alike domain using confusable characters.
- **Script-mixing policy** — rule that a label/identifier must be single-script or a small allowed combination; the core IDN spoofing defense.
- **Bidi control characters** — Unicode formatting codes (RLO U+202E, LRO, PDF, isolates) that reorder display without changing logical byte order.
- **Trojan Source (CVE-2021-42574)** — attack using bidi overrides to make source code display differently from how it compiles.
- **Default-ignorable code points** — characters (zero-width spaces, joiners, some controls) meant to have no visible glyph; suspicious in identifiers.
- **UAX #31** — Unicode Annex on identifier syntax (what may start/continue an identifier).
- **UTS #39** — Unicode Technical Standard on Security Mechanisms (confusables, skeletons, restriction levels).
- **UTS #46** — Unicode IDNA Compatibility Processing (how to map/validate domain labels).

## Going deeper

- **UTS #39, Unicode Security Mechanisms** — the normative source for the confusables data file (`confusables.txt`), the skeleton algorithm, and identifier restriction levels. Start here for any real implementation.
- **UAX #31, Unicode Identifier and Pattern Syntax** — defines what a well-formed identifier is; the profile you constrain usernames/code identifiers to.
- **UTS #46, Unicode IDNA Compatibility Processing** — the domain-label mapping and validation rules browsers and registries implement.
- **"Trojan Source: Invisible Vulnerabilities"** by Nicholas Boucher and Ross Anderson (University of Cambridge, 2021) — the paper that disclosed CVE-2021-42574 and CVE-2021-42694; read it for the bidi and homoglyph-in-source threat model.
- **RFC 3492 (Punycode)** and **RFC 5890/5891 (IDNA2008)** — the domain-encoding and internationalization specs underneath the `xn--` machinery.
- The **Unicode "confusables.txt"** data file itself — the actual mapping table; skim it once to see how coarse and how large the confusability space really is.

## Check yourself

1. Why is "reject all non-ASCII" both insufficient and harmful as an anti-spoofing policy?
2. What is a skeleton, and why do you compare skeletons instead of maintaining a blocklist of known-bad strings?
3. How does a browser's script-mixing policy defeat an IDN homograph attack, and what does the user actually see when it triggers?
4. In a Trojan Source attack, what exactly is the mismatch being exploited — what does the reviewer authenticate versus what runs?
5. You accept international usernames. Name the ordered stages of the input pipeline that guard against confusable collisions.

<details><summary>Answers</summary>

1. Insufficient because dangerous confusables exist *within* ASCII (`l`/`1`/`I`, `0`/`O`, `rn`→`m`), so an all-ASCII string can still spoof. Harmful because it breaks legitimate non-ASCII names (José, Müller, 北京), turning i18n support into a bug — and creates false confidence.
2. A skeleton is the canonical representative of a string's confusability class (per UTS #39): map each character to a prototype and renormalize. Two strings are confusable iff their skeletons are equal. You compute skeletons rather than blocklist because the attacker space is combinatorially enormous and cannot be enumerated — structural detection scales, lists don't.
3. The browser renders a label as native Unicode only if it's single-script (or an allowed trusted mix); a suspicious mix like Latin+Cyrillic fails the check and is shown as raw Punycode (`xn--...`). The user sees gibberish instead of `apple.com`, so the visual spoof collapses.
4. The reviewer authenticates the *display order* (what the editor shows after applying bidi controls); the compiler executes the *logical byte order*. Bidi override characters (e.g. U+202E) split the two so the same bytes read as benign to the human and malicious to the machine.
5. (a) Profile check — allowed scripts/chars per UAX #31 + UTS #39; (b) normalize — NFC plus Unicode case folding; (c) invisibility check — reject bidi/zero-width/default-ignorable controls; (d) skeleton-collision check against existing and protected names; (e) accept, storing both the raw code points and the skeleton, and log raw bytes.

</details>

## TL;DR

- Text security is **identity confusion**: an attacker makes string X pass as string Y for some authenticator (human eye, naive compare, code reviewer).
- **Homoglyphs/confusables** (UTS #39) render alike across scripts — and even within ASCII (`l`/`1`, `rn`/`m`). Detect with the **skeleton algorithm**, never a blocklist.
- **IDN homograph attacks** register look-alike domains; browsers defend with a **script-mixing policy**, showing suspicious labels as `xn--` **Punycode**.
- **Trojan Source (CVE-2021-42574)** uses **bidi override** characters so source code displays benign but compiles malicious. Ban bidi/invisible controls in code; fail CI on them.
- Universal defense: **normalize to a canonical form, compare/restrict on it, and make the invisible visible at trust boundaries.**
- Pipeline for untrusted identifiers: profile check → NFC + case fold → strip invisibles → skeleton-collision check → store raw + skeleton, log bytes not renderings.
- Distinguish **machine identifiers** (authenticated on — strict) from **display text** (shown, never authenticated — lenient but escaped when untrusted).
- Canon: UTS #39, UAX #31, UTS #46; Boucher & Anderson's *Trojan Source*; RFC 3492 Punycode.
