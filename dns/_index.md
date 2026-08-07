# DNS

From "what's a phone book" to surviving the 3 a.m. outage — a ten-rung ladder through how names become addresses.

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-Level Lesson](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [What DNS Is](./lessons/L01-what-dns-is.md) | DNS as a global, hierarchical, massively copied phone book — the shape that explains everything it does well and badly. |
| 2 | [The Resolution Path](./lessons/L02-resolution-path.md) | How one question walks the tree, referral by referral, until an authoritative server answers. |
| 3 | [Record Types](./lessons/L03-record-types.md) | The nine record types you'll actually meet, the rules that bind them, and the CNAME traps that bite everyone once. |
| 4 | [TTLs and Caching](./lessons/L04-ttls-and-caching.md) | Every answer ships with an expiry date — and everyone between you and the truth may serve leftovers until it passes. |
| 5 | [Zones and Delegation](./lessons/L05-zones-and-delegation.md) | How independently-run zones stitch the tree together, and why NS-record handoffs are where names quietly half-break. |
| 6 | [Debugging with dig](./lessons/L06-debugging-with-dig.md) | Impersonate every party in the resolution walk to tell a wrong record from a stale cache from a broken delegation. |
| 7 | [DNSSEC in Plain English](./lessons/L07-dnssec-plain-english.md) | Signed answers a resolver can prove weren't forged — a wax seal on the letter, not an envelope around it. |
| 8 | [Split-Horizon DNS](./lessons/L08-split-horizon.md) | The same name resolving differently depending on who asks — by design, and occasionally by disaster. |
| 9 | [DNS in Kubernetes](./lessons/L09-dns-in-kubernetes.md) | DNS as the cluster's live service registry, search-domain magic for short names, and the hidden tax on external lookups. |
| 10 | [Outage Anatomy and Architecture](./lessons/L10-outage-anatomy.md) | Why "it's always DNS," the shapes outages take, and how to design a zone and a 3 a.m. doctrine that survive them. |
