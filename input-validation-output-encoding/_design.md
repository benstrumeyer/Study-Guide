---
title: "Input Validation & Output Encoding — Design"
type: design
tags: [security, input-validation, output-encoding, design]
---

# Design: Input Validation & Output Encoding

Slug: `input-validation-output-encoding` · Cluster: `security`

Scope: the injection class (SQLi, XSS, command, template, path) across every trust boundary; validate on input, encode on output for the destination context; allowlists, canonicalization, parameterization.

## Concepts Ladder

1. the-input-output-pipeline (source vs. sink, sink determines treatment)
2. validation-vs-encoding-two-separate-jobs
3. allowlist-positive-validation-design
4. canonicalization-and-normalization
5. parameterization-as-structural-data-code-separation
6. context-aware-output-encoding
7. shell-and-filesystem-interpreter-boundaries
8. the-long-tail-of-interpreters
9. defense-in-depth
10. verification (fuzzing, property-based testing, exploit-then-fix)
11. secure-by-default-platform-design

## Lesson Table

| # | Title | One-line | Teaches |
|---|---|---|---|
| 1 | One String, Many Destinations | See why the same untrusted value needs a different treatment at every destination it flows to, and why validation and encoding are two separate jobs. | input/output pipeline (source vs sink), validate-on-input vs encode-on-output as distinct disciplines, untrusted input definition across every trust boundary |
| 2 | Allowlists: Designing What's Permitted, Not What's Forbidden | Replace ad hoc blocklist checks with an explicit positive-validation spec — type, length, range, format — that fails closed. | allowlist vs denylist / positive validation design, type/length/range/format constraints, reject vs sanitize-and-continue |
| 3 | Canonicalize Before You Validate | Learn why a validator can be bypassed unless input is resolved to one canonical form first — Unicode normalization, layered decoding, and dot-segment paths. | canonicalization and normalization, double-encoding / parser differentials, Unicode normalization attacks and homoglyphs, decode-then-validate ordering |
| 4 | Parameterization Beyond SQL | Generalize prepared statements into the universal pattern — data and command structure on separate channels — and apply it to every interpreter in your stack, not just SQL. | parameterization / data-code channel separation, structural fix vs escaping as compensating fix, generalizing across SQL, NoSQL, LDAP, GraphQL interpreters |
| 5 | Building a Context-Aware Encoder | Map every output context a value can land in — HTML body, attribute, JS string, URL, CSS — to its correct encoder, and find where the mismatch already exists. | context-aware output encoding, auto-escaping defaults and their escape hatches, encoding-context mismatch bugs |
| 6 | The Shell and the Filesystem: Argv Arrays and Path Containment | Close command injection by never invoking a shell, and close path traversal by resolving to a canonical path and checking containment before every file operation. | command injection via argv-array execution, path traversal and canonical-path containment checks, shell and filesystem interpreter boundaries |
| 7 | The Long Tail of Interpreters: Templates, Logs, and Structured Queries | Find every interpreter hiding in your stack beyond SQL/shell/HTML — template engines, NoSQL operators, XML parsers, log formatters — and apply the same discipline to each. | server-side template injection (SSTI) and sandboxed vs logic-full engines, NoSQL/structured-query operator injection, log injection / log forging, XML external entity (XXE) risk |
| 8 | Layering Compensating Controls Without Papering Over the Core | Add CSP, WAF rules, and egress filtering as a second line of defense — and learn to recognize when a team is substituting a compensating control for the structural fix it's avoiding. | defense-in-depth layering, structural vs compensating controls, residual risk after each layer, recognizing security theater |
| 9 | Proving the Boundary Holds: Fuzzing and Exploit-Then-Fix Tests | Stop trusting a validator or encoder by inspection — throw adversarial and randomized input at it in CI, and write the exploit test that fails once the fix lands. | fuzz testing and property-based testing of validation boundaries, adversarial payload corpora, exploit-then-fix regression tests, encoder correctness testing |
| 10 | The Architect: Making the Safe Path the Only Path | Design the platform — sanctioned libraries, lint/SAST gates, legacy migration, and rollout — so every engineer validates on input and encodes on output by default, without having to remember to. | secure-by-default platform design, org-wide lint/SAST/CI enforcement gates, sanctioned-library standardization per destination, legacy-code migration and team-wide rollout strategy |

## Rubric Dimensions

1. Boundary mapping: finding every input source and every sink it can reach in a real feature
2. Validation/encoding discipline: knowing which job a given boundary needs, and that one value can need several encodings for several destinations
3. Allowlist design: specifying permitted shape (type/length/range/format) rather than trying to blocklist the bad
4. Canonicalization rigor: catching double-encoding, Unicode-normalization, and path-resolution bypasses before validation runs
5. Parameterization generalized: applying data/code channel separation to every interpreter, not just SQL
6. Context-aware output encoding: matching the correct encoder to HTML/attribute/JS/CSS/URL contexts and auditing escape hatches
7. Shell and filesystem hardening: argv-array execution and canonical-path containment checks
8. Long-tail interpreter coverage: template engines, structured-query operators, XML, and log formatters treated with the same discipline
9. Defense-in-depth judgment: telling structural controls from compensating ones and naming residual risk instead of theater
10. Verification rigor: fuzzing, property-based testing, and exploit-then-fix regression tests as proof, not inspection-by-eye
11. Secure-by-default platform design: sanctioned libraries, CI/lint gates, and legacy migration that make the safe path the default one
12. Org-wide rollout judgment: driving adoption and enforcement across teams rather than relying on individual engineer memory

## Crosslinks to Existing Corpus Guides

- owasp-top-10
- threat-modeling
- regex
- security-headers
- relational-databases
- express
- nodejs
- code-review
- cicd-pipelines
- testing-in-ci
- writing-good-tests
- api-design
- design-docs-adrs
