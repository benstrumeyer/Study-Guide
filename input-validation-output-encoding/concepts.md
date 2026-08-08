---
title: "Input Validation & Output Encoding — Concepts Ladder"
type: concepts
tags: [security, input-validation, output-encoding, concepts]
---

# Concepts Ladder

The route up, one rung at a time.

1. **The input/output pipeline** — Every value has sources it enters from and sinks it's used in, and each sink — not the source — determines what treatment the value needs.

   ```mermaid
   flowchart LR
     S1["Form field"] --> V["Value in transit"]
     S2["URL param"] --> V
     S3["API payload"] --> V
     V --> K1["SQL sink<br/>(needs parameterization)"]
     V --> K2["HTML sink<br/>(needs HTML encoding)"]
     V --> K3["Shell sink<br/>(needs argv-array)"]
   ```
   *The source tells you where a value came from; only the sink tells you what treatment it needs.*

2. **Validation vs. encoding: two separate jobs** — Validation asks "is this well-formed and permitted?"; encoding asks "how do I neutralize this for THIS destination?" One value can need multiple encodings for multiple destinations.
3. **Allowlist (positive) validation design** — Define the permitted set by type, length, range, and format, and reject everything else, rather than trying to enumerate the bad.
4. **Canonicalization and normalization** — Resolve input to one canonical form (Unicode normalization, decoding layers, path resolution) before validating or comparing it, or a validator can be trivially bypassed.

    ```mermaid
    flowchart TD
      A["Raw input"] --> B["Decode all layers<br/>(URL, HTML entity, Base64...)"]
      B --> C["Unicode normalize"]
      C --> D["Resolve path segments<br/>(., .., symlinks)"]
      D --> E["Canonical form"]
      E --> F["Validate / compare"]
      A -.->|"skip canonicalization"| G["Validate raw form"]
      G -.-> H["Bypassed by an alternate encoding<br/>of the same value"]
   ```
   *Validating before canonicalizing lets an attacker choose an encoding the validator never sees.*

5. **Parameterization as structural data/code separation** — Keep command structure and data values on separate channels so the interpreter can never parse data as syntax; this generalizes from SQL to every interpreter.
6. **Context-aware output encoding** — HTML body, HTML attribute, JS string, CSS, and URL contexts each require different encoding, and auto-escaping defaults plus their escape hatches determine where gaps hide.

   ```mermaid
   flowchart TD
     V["Value being output"] --> Q{"Which sink context?"}
     Q -->|"HTML body"| E1["HTML entity encode"]
     Q -->|"HTML attribute"| E2["HTML attribute encode"]
     Q -->|"JS string"| E3["JS string encode"]
     Q -->|"CSS"| E4["CSS encode"]
     Q -->|"URL"| E5["URL encode"]
     E2 -.->|"escape hatch, e.g. unquoted attr"| G["Gap where encoding doesn't apply"]
   ```
   *One value, one context per render — the escape hatches around auto-escaping are where gaps hide.*

7. **Shell and filesystem interpreter boundaries** — Command injection is closed by argv-array execution (never invoking a shell); path traversal is closed by canonical-path containment checks.
8. **The long tail of interpreters** — Template engines (SSTI), structured-query builders (NoSQL/LDAP/XML operators), and log formatters are all injection surfaces that need the same validate/encode discipline.
9. **Defense in depth** — Structural controls eliminate a vulnerability class by construction; compensating controls (CSP, WAF, egress filtering) reduce blast radius around a structural core and must never substitute for it.

    ```mermaid
    flowchart TD
      subgraph Core["Structural core, eliminates the class"]
        S1["Parameterized queries"]
        S2["Argv-array execution"]
        S3["Canonical-path containment"]
      end
      subgraph Compensating["Compensating controls, reduce blast radius"]
        C1["CSP"]
        C2["WAF"]
        C3["Egress filtering"]
      end
      Core --> Compensating
      Compensating -.->|"never substitutes for"| Core
   ```
   *Compensating controls wrap the structural core; they don't replace it.*

10. **Verification** — Fuzzing, property-based testing, and exploit-then-fix regression tests are how you prove a validation/encoding boundary holds, instead of trusting it by inspection.
11. **Secure-by-default platform design** — Make validate-on-input and encode-on-output the path of least resistance org-wide, via sanctioned libraries, lint/SAST/CI gates, and legacy migration.
