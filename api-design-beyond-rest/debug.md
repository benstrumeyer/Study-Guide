# API Design Beyond REST: Debugging at Staff Level

> How GraphQL, gRPC, and tRPC boundaries actually fail in production — the failure taxonomy, the first-fifteen-minutes triage order, and the nightmare bugs that hide inside a typed contract.

Debugging a contract boundary is different from debugging a service, because the bug lives *in the agreement between two sides* — and each paradigm relocates the agreement somewhere different. GraphQL puts it in the query shape and the resolver tree; gRPC puts it on the wire and in the tag space; tRPC puts it in the TypeScript build. So the same symptom — "the write didn't take" — has a different fault line in each. This playbook is organized around that: where each layer breaks, the order you look, how you cut the search space, and when you stop root-causing and stabilize. Pair it with [tools.md](./tools.md), which covers the instruments; this page covers the *judgment*.

---

## How this layer fails

The characteristic failure modes here are not generic "the server returned 500." They're specific to contracts that let clients describe work, that encode identity in tag numbers, and that infer types across a build.

- **Partial success that reads as total failure.** A GraphQL response carries `data` *and* `errors` at once — one field's resolver threw, the rest resolved fine. A client that checks only "was there an error?" throws away a perfectly good 80% of the response and reports a total outage. The server did the right thing; the client's error model is too coarse ([L05](./lessons/L05-graphql-operational-reality.md)).
- **The N+1 that only wakes up in production.** A resolver that independently queries per-item is invisible at N=3 in dev and lethal at N=3000 in prod. The bug was always there; the *data volume* is the trigger ([L04](./lessons/L04-resolvers-and-the-n-plus-one-problem.md)).
- **Silent wire corruption from tag reuse.** A protobuf field renumbered or a tag recycled doesn't error — it *misinterprets*. Field 2 was `email`, someone reused tag 2 for `phone`, and now old clients write emails into the phone slot. No exception, just wrong data flowing quietly ([L07](./lessons/L07-grpc-at-the-edges.md)).
- **Nullability collapse.** A field declared `String!` returns null because of one bad row, and per GraphQL's non-null propagation the *entire enclosing object* — sometimes the whole response — collapses to null. One flaky field nukes data the client should have gotten ([L03](./lessons/L03-graphql-schema-and-type-system.md)).
- **The browser-can't-speak-gRPC wall.** Everything works service-to-service and `grpcurl` is green, but the React app gets nothing, because native gRPC doesn't run in browsers and the gRPC-Web / Connect translation layer is misconfigured or missing ([L07](./lessons/L07-grpc-at-the-edges.md)).
- **Runtime input that the types swore couldn't exist.** tRPC's inferred types vanish at runtime; a caller (or attacker) sends a payload that doesn't match, and a procedure that trusted its typed input crashes or corrupts, because the compiler guaranteed the shape *your code* saw, not the *bytes on the wire* ([L08](./lessons/L08-trpc-end-to-end-type-safety.md)).
- **The duplicated side effect.** A network hiccup left the client unsure the write landed, so it retried a non-idempotent mutation — double charge, double order. The transport was at-least-once; the write assumed exactly-once ([L09](./lessons/L09-cross-cutting-versioning-pagination-idempotency.md)).
- **Deploy skew in the contract.** The schema the client compiled against and the schema actually running diverged — a field added in staging but not prod, a proto build one version behind, a federated subgraph that composed differently than expected.

---

## The triage sequence

The first fifteen minutes decide whether you're debugging the right layer. The order below is deliberate — each step either resolves the incident or hands you a sharper question for the next.

**First: read the actual response body, not the status code.** This is the single most-skipped move and the most valuable. In GraphQL the HTTP status is often `200` while the real story is in the `errors` array alongside partial `data` — the status code is nearly meaningless. In gRPC the status code *is* meaningful (gRPC has its own status codes distinct from HTTP), so read *that*, not the HTTP layer wrapping it. You look at the body first because in these paradigms the body is where the contract speaks; the transport status is a lossy summary that routinely lies about GraphQL and points at the wrong layer for gRPC-Web.

**Second: is the contract itself intact, or is behavior behind it wrong?** Pull the live schema — introspection for GraphQL, reflection for gRPC, the compiled types for tRPC — and confirm it matches what the client thinks it's calling. An enormous fraction of "the API is broken" incidents are deploy skew: the running contract and the expected contract diverged. Ruling this out *second* is cheap and eliminates a whole class before you waste time in application logic.

**Third: which side is wrong — client, contract, or server?** Cut the client out. Hand-call the server (`grpcurl` for gRPC, a raw query in the schema explorer for GraphQL, a direct procedure call for tRPC). If your isolated call succeeds, the bug is in the caller's construction of the request; if it fails identically, it's server-side. You do this third because it's only worth the effort once you know the contract is intact and the body has told you what "wrong" even means.

The *why* of this order: you move from cheapest-and-most-common (misread body, deploy skew) toward most-expensive (isolating and reproducing), and each step shrinks the space the next one has to search. Jumping straight to reproduction before reading the body is how engineers spend an hour reproducing a "failure" that was a partial success the client mishandled.

---

## Localizing the fault

The goal is always the same: cut the search space in half with each move. What "half" means is paradigm-specific.

**Bisect the query, not the codebase (GraphQL).** A failing or slow operation that selects fifteen fields is fifteen suspects. Delete half the selection set and re-run. If it still fails, the culprit is in the remaining half; if it recovers, it's in the half you removed. A few iterations isolate the exact field — and therefore the exact resolver — without reading a line of server code. This works because GraphQL lets the *client* control the query shape, which means you can shrink the failing surface interactively. Depth bisection works the same way for a suspected DoS or slowness: cap the nesting and watch where the cost falls off.

**Bisect the fleet by version (gRPC).** Wire-corruption and evolution bugs are almost always "works on the version that compiled against schema vN, breaks against vN+1." So bisect by *deployed version*, not by code path: pin the caller and callee to matched schema versions and the bug vanishes; mismatch them and it returns. That immediately tells you it's an evolution/tag problem rather than a logic problem, and points at the exact schema change to audit.

**Bisect the build graph (tRPC).** When a tRPC break appears, the question is *where in the shared build did client and server stop agreeing*. Because the compiler is the contract, `git bisect` over commits with `tsc --noEmit` as the test is unusually powerful — it pinpoints the exact commit where the types diverged, and the diff at that commit is the contract change. The type error's *location* is also its own bisection: it names the exact call site that no longer matches.

**Bisect delivery vs. effect (idempotency bugs).** When a side effect duplicated, split the question: did the *request* arrive twice, or did one request produce two *effects*? Check the transport logs for retries first. Two inbound requests means a delivery/retry issue (fix: idempotency key dedup). One request, two effects means a logic bug in the handler. These are opposite fixes, so decide which half you're in before touching either.

---

## The hard bugs

**The production-only N+1.** The nightmare: green in every test, catastrophic under real data. You corner it by never trusting the code review — you *count backend calls* under production-like N. Instrument the call site, run the query at N=50 in a load test, and read the number against the theoretical minimum (2, for a batched loader). A DataLoader that "should" batch but was constructed per-field instead of per-request will still show N+1 in the count even though the code looks correct. The count is truth; the code is hypothesis ([L04](./lessons/L04-resolvers-and-the-n-plus-one-problem.md)).

**The silent tag-reuse corruption.** The nightmare: no error, just wrong data, discovered days later when someone notices phone numbers in the email column. It's a heisenbug of sorts — it only manifests when an old reader meets a new writer (or vice versa), so it hides in mixed-version fleets and disappears the moment everything's on one version. You corner it by treating the tag space as a permanent ledger and running `buf` breaking-change detection against the *released* schema in CI, so the reuse can never merge. Once it's in prod, you corner it by version-bisecting the fleet (above) until the field that changed identity reveals itself ([L07](./lessons/L07-grpc-at-the-edges.md)).

**The nullability cascade.** The nightmare: a client reports "the whole user object came back null" and the server logs show the user was fetched fine. What happened is one non-null field (`String!`) resolved to null because of one bad row, and non-null propagation collapsed the enclosing object — possibly a large chunk of the response — to null to honor the `!` promise. You corner it by reading the `errors` array (the *real* failure is reported there even though `data` shows null) and tracing which single field threw, then deciding whether that field should have been nullable all along. The fix is usually a schema honesty correction, not a data fix ([L03](./lessons/L03-graphql-schema-and-type-system.md)).

**The works-in-grpcurl, dead-in-browser bug.** The nightmare: every service test passes, the on-call `grpcurl` probe is green, and the web client gets nothing — because browsers cannot speak native gRPC and the gRPC-Web / Connect proxy layer is the actual broken component, invisible to every native-gRPC tool you reached for. You corner it by *reproducing from the browser's transport*, not from a native client — the moment a native call works and a browser call fails identically, you've localized it to the translation layer, and you stop testing the services entirely ([L07](./lessons/L07-grpc-at-the-edges.md)).

**The retry double-effect.** The nightmare: intermittent duplicate charges/orders that you cannot reproduce on demand because they require a network failure at exactly the wrong instant — a genuine heisenbug driven by timing you don't control. You corner it not by reproducing but by *auditing for idempotency*: any mutation or RPC with a side effect that lacks a client-generated dedup key is a suspect, independent of whether you've caught it duplicating yet. The fix precedes the reproduction, because the class of bug is identifiable from the code shape alone ([L09](./lessons/L09-cross-cutting-versioning-pagination-idempotency.md)).

---

## False trails

These symptoms reliably point people at the wrong cause. Recognizing them saves the wasted hour.

- **HTTP `200` on a GraphQL error.** People assume `200` means success and hunt for a phantom client bug. The failure is sitting in the `errors` array of a `200` body. *Always read the body.*
- **"The database is slow."** A GraphQL latency spike sends people to tune the database, when the trace shows the DB is fine and the query is issuing 3000 small calls it should have batched into one. The fix is a loader, not an index. Fan-out masquerades as slowness.
- **"gRPC is down" when only the browser is affected.** Native service calls work perfectly; the browser path through gRPC-Web is broken. People debug the healthy services for an hour. The transport boundary, not the service, is the fault.
- **"The types are wrong" in tRPC.** A red squiggle at a call site looks like a client bug, but in tRPC a client type error usually means the *server's* contract changed underneath it — the client is faithfully reporting a server-side break. Chase the server change, not the call site.
- **A schema change that "didn't do anything."** `buf` passed, so people assume the change is safe — but wire-safe isn't behavior-safe. An added field old servers silently ignore can break a new client that expects it. Passing the breaking-change check is necessary, not sufficient.
- **Blaming the client for over-fetching.** A slow screen gets pinned on the client asking for too much, when the real issue is an expensive resolver or missing persisted-query defense. The query shape is a symptom; the resolver cost is the cause.

---

## When to stop debugging

Staff-level judgment is knowing that root cause is not always the first job — *stopping the bleeding* is. You stop root-causing and stabilize when the incident is actively harming users or data and a mitigation exists that's faster than the fix.

**Mitigate-first triggers, by paradigm.** A GraphQL query is melting the database via N+1 or a cost-bomb query — don't diagnose it live; **kill the query** with a depth/complexity limit or a persisted-query allow-list, then find the resolver later. A protobuf tag-reuse corruption is writing bad data — **stop the writes** (roll the offending version back) before you trace which field flipped, because every minute of debugging is more corrupted rows. A tRPC deploy broke the contract — **roll back the deploy**; the type error is trivially reproduced in CI afterward, and CI is not a production outage. An idempotency bug is double-charging — **flip the write off or force the dedup path** before you reproduce the race, because you cannot un-charge a customer while you think.

**The rollback-first bias.** For contract bugs specifically, rollback is unusually clean because the previous version's contract is a known-good state. Unlike a data migration, reverting a schema deploy usually restores the exact prior agreement. When in doubt and users are hurting, revert to the last version whose contract you trust and root-cause in calm.

**Preserving evidence while you stabilize.** The discipline is to stabilize *without destroying the crime scene*. Before you roll back: capture the failing response bodies (the `errors` array, the gRPC status detail), snapshot the currently-deployed schema (introspection JSON or reflection output — this is the *only* record of the broken contract once you revert), save a representative failing request so you can replay it, and note the exact deployed versions on each side. A rollback that erases the schema you were about to diff has cost you the root cause to save the users — do both: snapshot, then revert. The postmortem is written from the evidence you had the presence of mind to grab in the first five minutes.

---

## See also

- [tools.md](./tools.md) — the instruments this playbook reaches for, and what to wire up before the incident
- [concepts.md](./concepts.md) — the concept ladder; every failure here maps back to a rung
- [debugging](../debugging/_index.md) — the general systematic-debugging discipline underneath this domain-specific playbook
- [incident-response](../incident-response/_index.md) — the mitigate-first / preserve-evidence discipline, generalized
- [contract-testing](../contract-testing/_index.md) — catching contract breaks before they become incidents
