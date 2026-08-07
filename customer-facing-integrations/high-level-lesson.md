# Customer-Facing Integrations — The Complete Mini-Course

> Standalone voice-Q&A companion. This single file carries the whole ladder — Platform Mindset through Versioning & the Long Game — in enough depth to hold a real bidirectional conversation about it without any other file open. Read it once top to bottom, then use it as the shared context for a spoken back-and-forth: ask "explain the OAuth part again slower," or "quiz me on rung 7," or "why does rung 3 store a hash instead of the key," and the answer should already be sitting in here.

## How to use this file in a voice conversation

Treat each of the ten Parts below as one sitting. Read a Part, then talk it through out loud — restate the Handle in your own words, walk the worked example without looking, and only then check yourself against the quiz at the end of that Part. If you get a quiz question wrong, that's a signal to re-read the mechanism section for that Part, not to memorize the answer and move on. The Parts build on each other in order — Part 3 assumes you already have Part 2's vocabulary (resources, identifiers, contract fields), Part 5 assumes Part 3's credential vocabulary (bearer, hash, revoke), and so on — so if a later Part feels confusing, the fix is usually to go back one or two Parts, not forward.

---

## Part 1 — Platform Mindset

**Handle:** *"A public API is a product whose customers you'll never meet and can never call back."*

### The mechanism

Start with the ordinary case: you build a feature for your own frontend. You know every caller — it's your own team's code, sitting in the same repo or at worst the same monorepo. If you rename a field, you grep for every call site, fix them, and ship. If something breaks, a teammate messages you before lunch. This loop — change, break, notice, fix — is fast, cheap, and forgiving, because the set of callers is small, known, and reachable.

A public API destroys every part of that loop at once. The moment you publish an endpoint at a URL strangers can reach, your callers become an *open set*. You don't know how many there are. You don't know what they built, how deeply their business depends on it, or whether the engineer who wrote the integration still works at their company. They're not in your Slack. They didn't file a ticket saying "hey, I'm hitting `/v1/invoices` every night at 2am as part of a billing reconciliation job." You find out they exist only when you change something and their system quietly starts failing — sometimes days or weeks later, when someone on their end finally notices the reports stopped generating, or the sync silently stopped syncing.

Two properties compound to make this categorically different from internal work, and they feed each other:

**Invisible customers.** You cannot enumerate them, cannot contact them, and usually cannot even reliably observe them. Low traffic on an endpoint in your own metrics does not mean low risk — the integrator with the fewest calls per day can be the one with the highest blast radius, because a monthly billing reconciliation job that runs once and matters enormously looks, in a traffic graph, identical to an abandoned integration nobody cares about. You cannot distinguish the two from the outside.

**One-way doors.** Internally, a bad decision costs you a refactor — expensive, maybe embarrassing, but bounded. Publicly, a bad decision costs you a multi-quarter deprecation project, or it costs you forever if you never manage to walk it back. Every field you add, every behavior you don't explicitly reserve the right to change, becomes something somebody, somewhere, will eventually depend on — including behavior you never intended to promise. This is **Hyrum's Law**: with enough consumers of an API, it does not matter what your documentation says you promised; all *observable* behavior of the system will eventually be depended upon by somebody. If your API happens to return an array in a particular order purely as an artifact of your current implementation, and that order holds steady for two years, some integrator's code will eventually assume that order is guaranteed — not because you told them to, but because it never changed, so why wouldn't they? You "optimize" the underlying query, the order shifts, and from their side, you broke a promise. You never wrote that promise down. It doesn't matter. It was still a promise, functionally, because they built on it.

Because you can't see your customers, you can't warn them individually before a change. Because every change is a one-way door, you can't safely guess who's affected and skip the warning. The only way out of this bind is to treat the *API surface itself* — not your internal implementation, the surface a stranger sees — as the actual product, and to design and change it with the discipline you'd apply to a legal document, not a code file you can quietly patch.

This reframes the entire job. Designing a public API is not "take the internal model and expose it over HTTP." It's product design for a customer segment that gives you almost no real-time feedback and communicates almost exclusively through two channels: silence (it's working, or nobody's using it — you can't tell which) and breakage (it stopped working, and now you find out, usually publicly, sometimes on a forum where "this company doesn't respect its API" gets typed by someone frustrated at 11pm). Your job is to make the correct usage of your API easy, and the wrong assumptions hard to accidentally form — because you will not be in the room to correct anyone when they get it wrong.

### Worked example

Your team ships a `debug_info` object on API responses "just for a couple weeks while we investigate a data quality issue." Three weeks pass, the investigation wraps up, and someone finally goes to remove the field. It turns out a customer's finance team built a nightly script that reads `debug_info.raw_batch_id` to reconcile against their own internal ledger — nobody at your company knew, because nobody asked permission, because the field was reachable and therefore usable. Removing it breaks their reconciliation silently, on a schedule you don't control, discovered by them days later. The lesson isn't "that specific field was a mistake" — it's that *there is no such thing as a temporary public field*. If it's reachable, it will get built on, and "temporary" becomes "load-bearing" the moment the first integrator ships against it. The fix, in hindsight, was either: don't expose it at all (log it server-side, keep it out of the public response), or expose it behind a clearly marked, explicitly-disclaimed unstable namespace that says outright "this may disappear without notice" — which changes almost nothing about integrator behavior in practice (people build on beta fields constantly) but at least gives you political and legal cover when you pull it.

### Check yourself

1. Why is "nobody's complained about this endpoint, so traffic on it is probably safe to remove" an unreliable signal?
2. Explain Hyrum's Law in your own words, with an example that isn't the one used above.
3. What's the practical difference between "documented as stable" and "technically observable" in a public API response, and why does an integrator's behavior track the second one, not the first?

*(Self-check, don't skip ahead: (1) low visible traffic doesn't mean low real usage — your metrics might not capture the caller, or the caller might hit the endpoint rarely but critically, like a monthly job; silence in your dashboard isn't silence from every real user, it's just silence from the ones who haven't been hurt yet. (2) any reasonable example works — the core shape is "an implementation detail that was never promised becomes depended-on purely because it stayed stable long enough that people stopped questioning it." (3) documented-as-stable is what you've explicitly committed to maintain; technically-observable is everything a caller can actually see or infer, whether you meant to promise it or not — and per Hyrum's Law, integrators build on what they can see, not on what your docs say they're allowed to see, so your real contract is bigger than your written one.)*

---

## Part 2 — The Public Contract

**Handle:** *"You're designing a UI — the users just happen to be code."*

### The mechanism

A conversation tolerates ambiguity. You can say "the recent ones" to a teammate and they ask "recent as in today, or this week?" and you clarify in five seconds. A contract cannot do that — it has to spell out exactly what "recent" means, in writing, in advance, because nobody is going to be in the room when it's read months or years later. Your internal endpoints are conversations: you and the frontend team share a Slack channel, and when something's unclear, someone asks. Your public API is a contract: the people reading it are strangers you'll never meet, writing code you'll never review, deployed on a timeline you don't control. Ambiguity in a contract doesn't get resolved by a question — it gets resolved independently, differently, by every integrator who reads it, and you find out you had three different interpretations live in production when you try to change something and three different things break in three different ways.

This lesson is about the actual clauses of that contract, and three of them carry almost all the weight.

**Resources over actions.** Internal APIs often grow around procedures — `POST /doThing`, `POST /processOrder`, `POST /recalculatePricing`. That's tolerable when the only caller is your own frontend, written by someone who can read your backend source or walk over and ask a question. It's a disaster for a stranger, because a verb-shaped API has no shared grammar — every endpoint is its own one-off dialect that has to be learned individually, from scratch, with no way to generalize from one endpoint to the next. A resource-shaped API — nouns (`/invoices`, `/customers`), with a small, fixed set of things you do to any noun (list, fetch, create, update, delete) — means an integrator who reads *one* endpoint's docs can correctly guess the shape of every other endpoint. That guessability is the entire point: it's what lets someone build against your API from a single example, without ever filing a support ticket.

**Identifiers as promises.** An ID is the one piece of data a caller is guaranteed to persist somewhere outside your system — their own database, their logs, a script running unattended for years. That makes an ID format one of the most durable commitments you will ever make, whether you intended it to be or not. Hand out sequential integers (`/orders/4821`) and you've told the world three things you probably didn't mean to say: roughly how many orders exist, that order 4820 probably exists too and can likely be enumerated, and that IDs are guessable well enough to be worth trying against. Opaque, type-prefixed, randomly generated identifiers (`ord_9f8c2a...`) leak none of that — and the prefix is free documentation, since anyone staring at a raw ID in a log file instantly knows what kind of object it names. The other identifier promise is permanence: once an ID is issued, it has to keep resolving to the same object forever, or to an unambiguous "this is gone" response — you cannot reach into a stranger's codebase and update what they already persisted.

**Pagination as the shape of "many."** Every list endpoint eventually returns more than fits in one response, and *how* you signal "there's more" is a contract decision, not an implementation footnote. Offset-based pagination (`?page=3&per_page=50`) reads intuitively but silently corrupts under concurrent writes: insert a row while someone's paging through, and they'll either see an item twice or skip one entirely, with no error, no warning — they'll just have a wrong total and never know why. Cursor-based pagination (`?after=ord_9f8c2a...`) is stable under mutation because the cursor anchors to a specific item's identity, not a numeric position, so an insert elsewhere in the collection doesn't shift what the cursor points at. For a public API where you can't control the client and can't guarantee anyone will notice silent data corruption, cursors are almost always the right default.

Underneath all three sits one discipline: decide, explicitly and in writing, what's part of the contract and what's an implementation detail — and make that line visible in the response itself, not just in an internal doc. Fields you return are contract. Fields you don't return are free to change later. The trap is the unmarked middle ground: internal fields that leak into a response "because the object happened to have them," with nobody deciding on purpose. Once a field is visible, per Hyrum's Law from Part 1, someone will build on it whether or not you documented it as safe to depend on. Hiding a field costs nothing. Un-hiding a field you shipped by accident is a multi-quarter project.

### Worked example

A team designs an `invoices` resource. They pick `inv_` + 24 random base62 characters as the ID format (opaque, unguessable, self-documenting via the prefix) instead of their database's native auto-increment integer. They draw a hard line on fields: `id`, `status`, `amount_due`, `currency`, `customer_id`, `created_at` are returned and promised — every one of them is now a contract field they'll maintain or formally deprecate. `internal_risk_score` (a fraud-model output that changes shape whenever the model changes) and `billing_engine_batch_id` (an implementation detail of the job that generated the invoice) are deliberately *not* returned, because exposing them would silently make an internal implementation detail into a public promise. They pick cursor-based pagination as the house style for every list endpoint, not just this one, so an integrator who writes one pagination helper against `/invoices` can reuse it unmodified against `/customers`. They also design one consistent error envelope — `{"error": {"code": ..., "message": ..., "param": ...}}` — used identically across every endpoint, so a stranger's error-handling code never has to branch on which resource failed.

### Check yourself

1. Why is a sequential integer ID worse for a public API than an opaque, prefixed ID, even if your internal database genuinely uses sequential integers as primary keys?
2. What specifically goes wrong with offset-based pagination under concurrent writes, and why does anchoring to a cursor avoid it?
3. A teammate proposes "let's just return the whole database row — it's easier, and we'll tell people in the docs which fields to ignore." What's the actual flaw in that plan?

*(Self-check: (1) sequential IDs leak information you didn't mean to share — roughly how many records exist, that neighboring IDs probably exist too — and invite enumeration/guessing; they also weld your public contract to your internal storage strategy, so an internal primary-key change becomes a public breaking change. An opaque ID decouples the two completely. (2) offset pagination identifies a page by position — "skip N, take M." An insert or delete before the current position shifts every later page, so the client silently sees a duplicate or misses a row, with no error. A cursor anchors to a specific item's identity, so insertions/deletions elsewhere don't move what it points at. (3) every field in a response becomes something some integrator depends on, whether or not the docs say to ignore it — "please ignore this field" is not an enforceable contract, only "we never sent it" is. It also silently makes your internal schema part of your public API, so a harmless internal refactor becomes a breaking change you didn't budget for.)*

---

## Part 3 — API Keys

**Handle:** *"A key is a password for a program: long, secret, and revocable."*

### The mechanism

An API key is a password with no username attached, handed to a program instead of a person. That single fact explains nearly every design decision in this Part. Because there's no username riding alongside it, the key itself has to carry identity — which is why you prefix and structure it. Because it's handed to a program, it usually ends up living in a config file, an environment variable, or a CI secret store — all of which leak more often and more mundanely than a human's memory does — which is why you never store the key in a form you could hand back to an attacker. And because programs run in different environments (a laptop, staging, production), you need a way to say "this key is only allowed to touch fake data" versus "this key can charge real cards" — which is why live and test keys are a first-class distinction baked into the credential, not a naming convention someone made up once and hoped everyone would follow.

An API key is a **bearer credential**: whoever presents it gets whatever access it grants, with no additional proof of identity required. That's the entire trust model, and it's worth sitting with how thin it actually is compared to the alternatives. A password usually rides alongside a username and often a second factor. An OAuth access token (Part 5) rides inside a signed envelope with an expiry and a negotiated scope. An API key is typically just a long random string sent in a header on every request — and if someone else has the string, as far as your server is concerned, they *are* your integrator. This thinness is a feature, not an oversight: there's no handshake, no redirect dance, no refresh flow. A developer pastes a string into a config file and starts making requests. That's why API keys remain the right permanent choice for machine-to-machine integrations with no human user to authenticate on behalf of — a billing cron job doesn't need OAuth, it needs a key.

Given that thinness, three design moves absorb almost all the risk.

**Prefixing.** A raw random string tells you nothing on sight — test or live? Which product issued it? Should a secret scanner even flag it? Compare `f3a9c1e8b2d74a6f91c0e5d8a7b3f210` to `sk_live_f3a9c1e8b2d7…`. The prefix is a fixed, non-secret label; everything after it is the actual entropy, so publishing your prefix scheme in your docs (you should) costs the entropy nothing. It costs an attacker nothing to guess the prefix — but it costs your incident responders nothing to grep for it, and it's exactly what lets GitHub's secret scanning, GitGuardian, and similar services detect a leaked key in a public repo within minutes and notify you automatically. An unprefixed random string is indistinguishable from a UUID or a session token, so nobody can build that detection against it.

**Hashing.** Here is the mistake that matters most in this whole Part: storing the usable key itself in your database. If your `api_keys` table has a column holding the actual key string, then anyone with read access to that table — a compromised credential, a leaked backup, a curious contractor, an injection bug — can use every key in it immediately. You've turned "read access to one table" into "full API access to every customer at once." The fix mirrors password storage: store a one-way hash, never the key. When a request arrives with `sk_live_abc123...`, you hash the presented value and compare to the stored hash; a match authenticates the request. Nobody — not you, not an attacker who steals your whole database — can reconstruct the original key from a hash. The real consequence: **you can only show the full key to the customer once, at creation time**, because you never stored it. Every key dashboard you've ever used that shows `sk_live_••••••••wXyz` for existing keys is displaying a separately-stored plaintext *fragment* — the last 4 or so characters, kept purely for human recognition — alongside the hash used for actual verification. One important detail people get backwards: password-hashing algorithms like bcrypt or argon2 are deliberately *slow*, to defend against brute-forcing low-entropy human-chosen passwords. A 256-bit random key has enough entropy that brute-forcing the hash is already infeasible regardless of speed, so a fast cryptographic hash like SHA-256 is the correct choice for keys — using a slow hash here just adds needless latency to every single API call, since you hash the presented key on every request to compare it.

**Live vs. test.** A developer integrating with your API needs to write code, run it, watch it fail, fix it, run it again — often dozens of times — before trusting it anywhere near real data. If the only available key touches production, every one of those iterations risks a real email, a real charge, a real record some human downstream has to notice and clean up. Live/test key pairs give every account two parallel universes: a test key hitting a sandboxed environment (Part 9 covers what a good sandbox looks like), a live key hitting the real one, with identical endpoints, identical shapes, identical error codes — so the code a developer writes against test keys is the exact code that runs against live keys, no separate "test SDK" to learn. This separation doubles as a safety valve for you: if a key ever gets logged accidentally or pasted into a support ticket, the blast radius depends entirely on whether it's live or test — which is exactly why the prefix has to make that distinction unmissable at a glance, not buried in an internal database column.

**Giving programs revocable access.** A key isn't a one-time password, it's a standing grant, which means it needs a lifecycle: visibility into what it's been doing, and the ability to kill it instantly without touching anything else. Concretely, every key needs a customer-chosen label (so "the key our billing script uses" isn't a mystery six months later), a creation date, a `last_used_at` timestamp, and a revoke action that takes effect *immediately* — not on the next deploy, not after a cache expires. A customer who suspects a leak needs to be able to kill the key in the time it takes to click a button. That immediacy is a real engineering commitment: if your servers check keys against a cache that refreshes every ten minutes, "immediately" secretly means "within ten minutes," and that gap is exactly the window an attacker with a stolen key needs. Decide your actual revocation latency deliberately, measure it, and tell customers the real number instead of letting them assume zero seconds.

### Worked example

Issuing a key: generate at least 256 bits of entropy from a cryptographically secure random number generator (never a seeded or predictable source). Prepend the fixed prefix `sk_live_` or `sk_test_` depending on environment. Run the full string through SHA-256 before it ever touches disk. Store the hash, a last-4 display fragment, a customer label, timestamps, and a `revoked_at` column (nullable — null means active) — never the raw key. Return the full key in the creation API response exactly once; no later read of that resource, dashboard or API, can ever reproduce it. On every incoming request, hash the presented key, look up the hash, check that `revoked_at IS NULL`, and update `last_used_at`. Revocation is a single row update — flip `revoked_at` to now — and it must be picked up by the very next request, not eventually. A customer emailing support asking you to "just resend" a lost key gets a new key issued and the old one revoked — you cannot literally resend it, because you never stored anything that could be resent.

### Check yourself

1. Why is a fast hash (SHA-256) the correct choice for API keys, when a slow hash (bcrypt/argon2) is the correct choice for human passwords?
2. What real security property does a key prefix like `sk_live_` provide, beyond being cosmetically informative?
3. Why does a platform need multiple, individually labeled, individually revocable keys per account instead of one shared key per account?

*(Self-check: (1) passwords are low-entropy — humans pick memorable ones — so slow hashing defends against brute-force guessing; API keys are high-entropy random strings from a CSPRNG, so brute-forcing the hash is already infeasible regardless of hash speed, and since you hash on every single request, a slow hash adds pure latency with zero security upside. (2) it lets automated secret-scanning tools reliably detect your exact key format when it leaks into a public repo or log, triggering fast automatic notification, and it lets a human glance at a raw string and instantly know whether it's high-stakes (live) or low-stakes (test). (3) a single shared key ties every integration point together — rotating or revoking it breaks the billing cron job, the mobile app, and the internal dashboard all at once, and a leak from any one of them forces revoking all of them; separate labeled keys let you kill one integration without touching the others, and last-used timestamps let you tell which keys are actually load-bearing.)*

---

## Part 4 — Secret Rotation

**Handle:** *"Assume every key leaks; the only question is whether you can swap it without downtime."*

### The mechanism

Part 3 gave you a key that can be issued and revoked. This Part is about what happens *after* issuance, across the credential's entire lifetime. The mental shift: stop designing for "a key might leak" and start designing for "a key will leak, on a timeline you don't control, and you'll usually be the last to know." Keys leak in boring, unglamorous ways — committed to a public repo, pasted into a Slack channel, logged in plaintext by a customer's own crash reporter, sitting in a Postman collection someone exports and emails around, echoed into a CI build log. None of this requires a clever attacker. It requires an integrator to be a normal, busy engineer who copy-pastes a value once and then forgets it exists.

The old-world instinct is "we'll rotate keys when we suspect a leak." That's reactive, and reactive means slow — someone has to notice, decide, coordinate, and act, usually under pressure, usually after damage is already done. The platform-mindset instinct is: rotation is a *routine* operation, not an incident response. If rotating a key is as easy and safe as deploying a config change, people will do it proactively — on a schedule, before a contractor's access should lapse, before an employee who had the key leaves the company. If rotating a key is scary and can break production, nobody does it until it's forced on them — which is exactly when it's most costly.

Three mechanisms do the real work here, and conflating them is the single most common mistake:

**Rotation** introduces a new credential and retires an old one *without a gap where nothing works and without a moment where both credentials must be swapped atomically*. The key design constraint is **overlap**: the old key and the new key must both be valid for some window, so the integrator can update every system that holds the old value — servers, CI, background workers, mobile configs pushed via remote config — before the old one actually dies. Skip the overlap and you're not offering rotation, you're offering "regenerate and hope they update everything before it breaks at 2am."

**Revocation** is different in kind, not just degree: it's an immediate, one-way kill of a specific credential, triggered by suspected or confirmed compromise, not by a schedule. Revocation needs to be fast — seconds, not "next deploy" — and needs to invalidate the credential everywhere it's checked, which means your key-validation path can't be cached indefinitely somewhere that won't see the revocation. A revoke that takes 20 minutes to propagate because of a stale cache is a broken feature wearing a working feature's clothes.

**Expiry** is revocation's proactive, passive cousin: a credential dies on its own on a known schedule whether or not anyone acts. It matters for keys meant to be short-lived by design (sandbox test keys, temporary contractor access) and it matters as a backstop for keys that would otherwise never get rotated because nobody remembered — an org policy of "keys expire after 12 months unless renewed" catches the credentials that would otherwise live forever inside some forgotten cron job.

|  | Trigger | Speed needed | Risk if missing |
|---|---|---|---|
| **Rotation** | Scheduled / voluntary hygiene | Gradual, needs overlap window | Nobody rotates because it's scary; keys live forever |
| **Revocation** | Suspected/confirmed compromise | Immediate (seconds) | A known-leaked key stays live; damage compounds |
| **Expiry** | Time-based policy | Automatic, no human trigger | Forgotten keys accumulate as permanent attack surface |

Underneath all three sits a detection layer: **leaked-credential scanning**. External scanning — services like GitHub's secret scanning recognize your key's format (a stable prefix from Part 3 helps enormously) in public and private commits and can call a webhook you register, notifying you within minutes of your own customer's key showing up in a public repo. Internal scanning — your own logs, error trackers, and support-ticket systems are prime leak surfaces too: a customer pastes a stack trace containing an `Authorization` header into a support ticket, or your backend accidentally logs full request headers. Scanning your own systems for your own key format is table stakes, not optional hardening.

### Worked example

An integrator calls your "rotate" endpoint. You issue a brand-new key and mark it `active` while leaving the old key `active-overlapping` rather than immediately dead — nothing breaks for them at this exact moment, which is the entire point. You set a default grace period (commonly a week to 30 days depending on how core the credential is) and surface a countdown to the integrator via dashboard banner and email so it isn't a silent cliff. You email the account owner immediately on rotation — an *unexpected* rotation the owner didn't request is itself a security alarm, potentially a sign of account takeover — and again as the grace window closes. Separately and independently, a revoke action stays available at all times, even with no new key issued: "kill this specific key right now" has to work standalone, because sometimes the right move is "kill it and make them request fresh access," not "kill it and hand them a replacement." Meanwhile GitHub's secret-scanning webhook fires because someone accidentally committed the old, already-overlapping key to a public repo — your system auto-revokes it immediately (it was already scheduled to expire, but you confirm and alert rather than wait) and notifies the account owner that a leaked key was found and killed.

### Check yourself

1. Why does a rotation flow that kills the old key the instant the new one is issued fail to deliver rotation's actual benefit, even though a new key was genuinely issued?
2. Name two real differences between revocation and expiry, beyond "one is manual, one is automatic."
3. What's wrong with measuring "revocation works" purely by checking that a database row's status flipped to `revoked`?

*(Self-check: (1) if the old key dies the instant the new one exists, the integrator gets no window to update every system holding the old credential — functionally the same risk as a hard cutover with a friendlier button. The entire value of rotation is the overlap period that lets migration happen without an outage. (2) revocation is event-triggered by a specific concern and typically needs speed and immediacy; expiry is time-triggered, needs no human decision at the moment it fires, and functions as a routine backstop rather than an incident response — they also usually have different UX, a deliberate confirmed dashboard action versus a silent background policy. (3) the database status only matters if every system authorizing requests actually checks current status before granting access — if auth reads from a cache or replica that isn't invalidated on revoke, the key keeps working in practice for however long that cache lives, regardless of what the database row says.)*

---

## Part 5 — The OAuth App Model

**Handle:** *"API keys are 'this is me'; OAuth is 'this app may act as me.'"*

### The mechanism

Two ways to let a guest into your house. Way one: hand them your own house key — the same one you use, no "guest" copy, no record of which door they opened or when. To revoke it, you have to change your own lock. Way two: punch a code into a keypad that opens only the front door, only between 9 and 5, and hand that to the guest. You can revoke it without touching your own key, see exactly when it was used, and the guest never learns your real combination.

API keys (Part 3) are the house key. They authenticate a *program* — your own backend, or a trusted server-to-server integration — and whoever holds the key can do anything it's scoped to do, forever, until rotated. That model breaks down the instant the actor isn't your own backend but a third-party app acting on behalf of *one of your individual users*. A user wants to connect "BudgetApp" to their bank data. BudgetApp is not your employee, not a system you trust with unlimited access, and definitely not someone who should ever see the user's password. The user wants to grant BudgetApp a narrow, revocable, inspectable permission — read my transactions, nothing else — without BudgetApp ever holding a credential that could impersonate the user everywhere else.

That's what OAuth's **authorization code flow** solves. It isn't really a login mechanism — it's a *delegation protocol*: a way for a resource owner (your user) to grant a specific, bounded capability to a specific, registered third party, mediated by you, without any secret ever passing through the third party's hands in a form that could be replayed as "I am this user."

Four actors, four trust levels — get this taxonomy right and everything else follows:

- **Resource owner** — your user, the person who owns the data and alone can consent to sharing it.
- **Client** — the third-party app (BudgetApp). Not trusted with the user's login credentials, and in the "public client" case (mobile app, single-page app) can't even be trusted to keep a secret confidential, since anyone can decompile the app or read the JS.
- **Authorization server** — you. You authenticate the user, show them what BudgetApp is asking for, record their consent, and mint short-lived proof of that consent.
- **Resource server** — also you (often the same service). It holds the actual data and checks incoming requests for valid proof of authorization before returning anything.

The core trick is that the flow never lets the client see anything long-lived until *after* an identity check has happened over a channel the client's front-end never touches. Walk it end to end:

1. **App registration, ahead of time.** Before any user is involved, BudgetApp's developer registers an OAuth app with you: a name, an exact `redirect_uri`, maybe a logo. You issue a `client_id` (public, safe to embed anywhere) and, for confidential clients, a `client_secret` (private, lives only server-side). This registration is what makes the whole system accountable — every grant traces back to a named, revocable app, never an anonymous caller.
2. **Redirect to you, with intent.** The user clicks "Connect" inside BudgetApp; BudgetApp redirects the browser to your `/authorize` endpoint with `client_id`, `redirect_uri`, the `scope` it wants (Part 6), and a `state` value for CSRF protection.
3. **You authenticate the user and ask for consent.** The user is now on *your* domain. BudgetApp's code never sees this login. You show a real consent screen: "BudgetApp wants to: read your transactions. It will NOT be able to: move money." User approves or denies.
4. **You redirect back with a code, not a token.** On approval, you redirect to BudgetApp's registered `redirect_uri` with a short-lived, single-use **authorization code**, plus the echoed `state`. This code is deliberately useless on its own — proof "the user said yes," not a usable credential.
5. **The client exchanges the code for tokens, server-to-server.** BudgetApp's *backend*, not the browser, takes the code and calls your `/token` endpoint directly, authenticating with `client_id` and `client_secret`. This hop never touches the user's browser.
6. **You return an access token (and usually a refresh token).** The **access token** is what BudgetApp actually uses on API calls, via `Authorization: Bearer`. It's short-lived by design — minutes to a couple hours — and scoped to exactly what was approved. The **refresh token** is longer-lived and lets BudgetApp mint new access tokens without re-prompting the user, until revoked or itself expired.

Why the two-step "code, then token" dance instead of just handing back a token directly at step 4? Because the redirect at step 4 travels through the user's browser — browser history, referrer headers, proxies, a nosy extension. Anything landing in a redirect URL is exposed to that entire surface. A single-use code that's worthless without a `client_secret` only the legitimate backend holds limits the blast radius of that exposure to almost nothing. A raw access token in the same spot would be directly usable by whoever intercepted it.

### Worked example

The consent screen a user actually sees:

```
BudgetApp wants to connect to your account
This will allow BudgetApp to:
  check Read your transaction history (read:transactions)
This will NOT allow BudgetApp to:
  x Move money or make changes to your account
  x See your login password
You can revoke this anytime from Settings > Connected Apps.
          [ Deny ]        [ Allow ]
```

And the server-to-server exchange behind it:

```
POST /oauth/token
grant_type=authorization_code
&code=ac_9fK2...
&redirect_uri=https://budgetapp.example/oauth/callback
&client_id=budgetapp_prod_client
&client_secret=REDACTED

--- 200 OK ---
{
  "access_token": "at_live_3f8a9c...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "rt_live_92e0b1...",
  "scope": "read:transactions"
}
```

Notice what's deliberately absent: the user's password, an unscoped "do anything" token, a refresh token with no expiry. Every field states a limit — `expires_in`, `scope` — or is scoped to exactly the grant approved.

Mobile apps and SPAs can't keep `client_secret` confidential, so they use **PKCE** (Proof Key for Code Exchange) instead: the client generates a random secret, sends its hash at the `/authorize` step, and presents the original secret at `/token` — closing the gap left by having no real client secret to authenticate with.

### Check yourself

1. Why does the authorization code flow hand back a *code* in the browser redirect instead of the access token itself?
2. What's the difference in trust level between `client_id` and `client_secret`, and why does that matter specifically for mobile apps?
3. A user clicks "revoke" on BudgetApp from your Connected Apps settings. What actually has to happen server-side for that to take effect?

*(Self-check: (1) the redirect travels through the comparatively exposed browser channel — history, referrer headers, proxies — so a single-use, otherwise-worthless code limits what an interceptor can do with it; the real token exchange happens server-to-server, authenticated with the client_secret, out of the browser's reach, which is the only channel that can safely carry something directly usable. (2) `client_id` is public and safe to embed anywhere, including client-side code; `client_secret` authenticates the app itself and must stay confidential — but mobile apps and SPAs can't actually keep anything in their binary or JS confidential, so they're "public clients" and need PKCE instead of relying on a secret they can't protect. (3) the access token(s) and refresh token(s) issued to that client for that user need to be invalidated in your token store so subsequent API calls using them are rejected by the resource server, and the refresh flow can no longer mint new access tokens for that grant.)*

---

## Part 6 — Scopes & Least Privilege

**Handle:** *"Ask for the keys to one room, not the whole building."*

### The mechanism

You handed a valet your car key — not your house key, not your office badge, not the key to a safe-deposit box — your *car* key, and only because you're standing right there watching them park it. If the valet company got breached tomorrow and every key they'd ever collected leaked, you'd want to know: could a stranger now get into your house? If the answer is no, it's because the key you gave out only ever opened one door.

That's what a **scope** is. Part 5's OAuth flow gave a third-party app a way to act on a user's behalf — but "act on a user's behalf" is dangerously vague until you say *which* behalf, for *what*. A scope is the sentence that finishes that thought: `read:contacts`, `write:invoices`, `read:orders`. It's the difference between "this app can act as you" and "this app can read your calendar and nothing else, and the user watched us say so in plain English before clicking Allow."

**Least privilege** is the discipline behind the mechanism: default to granting the smallest set of permissions that lets the integration do its job, and make it structurally awkward for an integrator to ask for more than they need. Not because you distrust developers — because you distrust *breaches*, and you can't un-leak a token. A compromised integration whose token only ever had `read:orders` is a bad afternoon. A compromised integration whose token had full account access because nobody bothered to scope it is a breach-notification email to every one of your users.

Every API call carries two layers of authorization that must *both* say yes, and understanding this is the whole lesson:

1. **What the user could theoretically permit** — their own role, plan tier, or account permissions inside your product.
2. **What the user actually did permit for this specific app** — the scopes attached to the token, decided at consent time.

The token's authority is the **intersection** of those two, never the union. A user who's themselves an admin with full account access can still install an integration and grant it only `read:orders` — the app gets read-only order access even though the user who authorized it could see everything. Scopes are a ceiling the user places on the app, not a grant of the user's own ceiling. This means your authorization check at request time isn't just "is this token valid" — it's "is this token valid, AND does it carry the scope this endpoint requires, AND does the user who granted it still hold that underlying permission themselves." That third check matters more than people expect: if a user's role gets downgraded after they authorized an app, the app's token shouldn't retain access the user no longer has. Scopes are necessary but not sufficient — the user's *live* permissions are still the outer bound.

Where teams get this wrong is treating scopes as a checkbox on a consent-screen UI rather than as the actual authorization model enforced on every single endpoint. If your API has fifty endpoints and your scope check only covers ten of them, the other forty run on ambient trust — "well, they got a valid token, so..." — which is the exact unscoped-blast-radius problem you were trying to solve, just hidden one layer down.

Design guidance that holds up in practice: name scopes `verb:resource` (`read:orders`, `write:orders`), coarse enough to be memorable, fine enough that dangerous actions get their own scope. Genuinely dangerous actions — deleting a customer, issuing a refund, changing a billing plan — deserve their own named scope even if exactly one endpoint sits behind it, because you want the consent screen to say the scary sentence out loud rather than have it ride along silently inside a general `write:orders` grant. Write the plain-language, one-sentence, user-facing description of a scope *before* you ship it — if you can't explain `write:orders` in a sentence a non-technical person understands in three seconds, the boundary is probably wrong. And support **incremental authorization** from day one: don't force an app to request every scope it might ever need at initial install. Let it request a minimal set up front and ask for more later, in context, when the user is about to use a feature that actually needs it — visibly, through a real fresh consent step, never a silent server-side escalation the moment a request hits a 403 (that's a scope bypass wearing incremental authorization's name).

### Worked example

|Scope|Grants|Sensitivity|
|---|---|---|
|`read:contacts`|List and read contact records|Low|
|`write:orders`|Create and update orders|Medium|
|`write:invoices`|Issue and void invoices|High|
|`delete:customers`|Permanently delete a customer and their data|High|
|`admin:billing`|Change the account's subscription plan and payment method|High|

An app starts with just `read:contacts` at install. Weeks later, the user turns on an invoicing feature inside the app, which triggers a *second*, visible consent screen — "Also: create and void invoices" — before the app is issued a new token carrying `read:contacts write:invoices`. The user sees and approves each grant of new capability, every time. If instead the platform silently upgraded the token's scope the moment the app hit a 403 on an invoice endpoint, that's not incremental authorization — it's the app effectively deciding its own permissions, and it defeats the entire point of asking.

### Check yourself

1. A user with full admin access authorizes a third-party app and grants it only `read:contacts`. Can that app's token ever be used to delete a customer record?
2. Why is folding a dangerous action like refund issuance into an existing broad scope (say, `write:orders`) worse than it sounds?
3. Why is it safer to launch a new API with even a coarse read/write scope split than with one single `full_access` scope, even if you're confident you won't need finer granularity soon?

*(Self-check: (1) no — the token's authority is the intersection of what the user could permit and what they actually granted, never the user's own ceiling; the token only carries `read:contacts`, so any endpoint requiring `delete:customers` must reject it with 403 regardless of the user's underlying role. (2) the consent screen for `write:orders` never mentions refunds, so users approve refund-issuance capability without ever seeing that sentence — a leaked token for what looks like a routine order-sync integration now carries the ability to move money. (3) splitting a scope later, once integrators already depend on the coarse version, is a breaking change — you either break every existing token or leave the old broad grant permanently available for backward compatibility, which defeats the narrowing entirely. Starting with even a minimal split costs little and preserves your ability to add finer scopes later without breaking anyone.)*

---

## Part 7 — Limits & Quotas

**Handle:** *"Every integrator is a stranger with a for-loop — cap them before they cap you."*

### The mechanism

Picture your public API as a single kitchen serving many restaurants, each sending in orders through the same door. If one restaurant starts sending a thousand orders a minute because their code has a retry bug, and there's no system managing the flow, every other restaurant's food comes out late or not at all. The kitchen didn't slow down for everyone on purpose — it just has no notion of "your turn is up" for any single customer. Rate limits and quotas are that notion: the mechanism by which a shared, finite resource (your servers, your database, your third-party API costs) gets divided fairly among unrelated parties who don't know or trust each other and can't coordinate among themselves. You're the only party positioned to enforce fairness, because you're the only one who can see all the orders at once.

Two mechanisms usually get bundled under "limits," and conflating them causes real confusion for both API designers and integrators:

**Rate limits** are about *velocity* — how many requests in how much time. They protect infrastructure from being overwhelmed in a burst, and reset continuously on a short rolling window: rate-limited at 2:00:05pm, maybe not by 2:00:10pm.

**Quotas** are about *volume over a billing or plan period* — how many requests, records, or units of some resource an account gets before the meter runs out, resetting on a long, predictable cadence (daily, monthly). Running out usually means "come back tomorrow" or "upgrade your plan," not "wait ten seconds."

Both exist because "unlimited" is a promise you can't actually keep once your API has more than one customer. Every plan tier you sell is, underneath, a limits configuration — free tier gets 100 requests/day and 1 req/sec, paid tier gets 100,000/day and 20 req/sec. The pricing page and the rate limiter are the same document viewed from different angles.

The failure mode that makes this whole Part necessary is the **noisy neighbor** problem. Without per-app or per-key isolation, one integrator's bug, traffic spike, or intentional abuse consumes capacity that other integrators paid for or were promised. A single shared budget with no partitioning is not a limits system — it's a system waiting for one bad actor to take everyone else down. The core engineering decision: **limits must be scoped to the smallest unit you can attribute traffic to** — per API key, or per OAuth app — never just per account, and never globally. If one account can spin up multiple keys or authorize multiple OAuth apps, account-level-only limits just move the noisy-neighbor problem *inside* the account instead of solving it.

There's a second, quieter failure mode: dishonest or unhelpful 429 responses. A bare "429 Too Many Requests" with no other information forces every integrator to guess your limits by trial and error, which produces more retries, more jitter, more load — the opposite of what the limit was protecting against. An honest 429 includes, at minimum: a `Retry-After` header telling the caller exactly when to retry; rate-limit headers on *every* response, not just 429s, so well-behaved clients can self-throttle before ever being rejected (commonly `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`); and a response body naming *which* budget was exceeded — rate or quota — because these need to feel different to the caller. A rate limit is "slow down, try again in a few seconds" — transient, self-correcting, no human action needed. A quota exhaustion is "you're done until next month unless you upgrade" — it should point at a concrete next step, because the integrator's own retry loop cannot fix it.

For the algorithm itself: **fixed window** (e.g. "100 requests per calendar minute") is simplest but allows a burst at window boundaries — a client can send the full limit right before the boundary and the full limit again right after, achieving nearly double the intended rate for a two-second span. **Sliding window** smooths that out at moderate implementation cost. **Token bucket / leaky bucket** allows short bursts up to a bucket size while enforcing a steady average rate, and is what most production API gateways use because it matches how real traffic actually behaves — bursty, not uniform. You generally don't need to invent this yourself; it's exactly what API gateway products and rate-limiting middleware already solve.

### Worked example

|Plan|Rate limit|Daily quota|Overage behavior|
|---|---|---|---|
|Free|60 req/min|10k req/day|Hard stop, resets at midnight UTC|
|Growth|300 req/min|250k req/day|Hard stop + upgrade prompt|
|Enterprise|Negotiated|Negotiated|Soft cap + account manager alert|

A Growth-tier integrator sends 500 requests in one second — well under their 250k daily quota, but far over their 300 req/min rate limit. They get a `429`, a `Retry-After: 4` header, and a body saying `"reason": "rate_limit_exceeded"` — a transient signal, no human action needed, just back off and retry. A different integrator on the same tier trickles requests slowly across the whole day but the calendar month is nearly over and their cumulative usage crosses 250,000 — they get a `429` (or a plan-specific error code) saying `"reason": "quota_exceeded", "resets_at": "..."`, with a link to upgrade. Same HTTP status, completely different meaning, and the response body is what tells them which situation they're actually in.

### Check yourself

1. What's the functional difference between a rate limit and a quota, and why does conflating them in your docs or error responses actually hurt integrators?
2. Why is limiting only at the account level insufficient once an account can create multiple API keys or authorize multiple OAuth apps?
3. Why should you expose remaining-budget headers on *successful* responses, not just on 429s?

*(Self-check: (1) a rate limit governs velocity over a short, continuously-resetting window and protects against bursts; a quota governs volume over a billing period and protects against total consumption tied to a plan. Conflating them means integrators can't tell a transient "slow down" from a hard "you're done until next month," so they build retry logic that's wrong for one of the two cases. (2) the account is no longer the smallest attributable unit — a single account with five keys or five OAuth apps can still let one misbehaving key or app starve the others, just now inside the account instead of across accounts; limits need to be scoped to the smallest identity you can actually attribute traffic to. (3) it lets well-behaved clients self-throttle *before* being rejected, turning the limit into a gauge integrators can watch rather than a wall they hit blind — this measurably reduces the number of 429s and the support tickets that follow them.)*

---

## Part 8 — Webhooks Out

**Handle:** *"Don't make them poll for news — call them when it happens."*

### The mechanism

Every mechanism so far in this course answers questions integrators ask: they send a request, you send a response. That's the inbound half of the platform. But a huge class of integrations don't want to ask questions — they want to know things *as they happen*. A payment succeeded. A shipment left the warehouse. A subscription was cancelled. An integrator could poll `GET /orders?updated_since=...` every 10 seconds forever, but that's expensive for them, expensive for you, and always a little bit late. What they actually want is for you to call *them*.

A **webhook** is an HTTP request your server makes to a URL the integrator gave you, carrying a payload describing something that just happened. It inverts the direction of the API: you go from being a server that only responds to being a client that also initiates. That inversion is why webhooks are hard — you're now making outbound HTTP calls to arbitrary third-party servers you don't control, over a network that fails in every way networks fail, and you have to do it reliably enough that integrators trust it more than polling. (If your platform also has a separate companion guide on *receiving* webhooks from other providers, this Part is the mirror image of that — you're now the sender, doing everything that guide told integrators to expect.)

Four moving parts, and almost every production bug traces back to conflating two of them:

**Events.** Something happened inside your system worth telling the outside world about — `payment.succeeded`, `subscription.cancelled`. An event is a fact, timestamped and immutable. You write it to a durable event log or outbox table in the *same transaction* as the state change that caused it, so the event can never be lost between the state change committing and the notification being queued.

**Subscriptions.** An integrator's app registers a webhook endpoint URL and tells you which event types it cares about — per-app or per-account configuration.

**Delivery attempts.** For each event matching a live subscription, you make an HTTP POST to the subscriber's URL with a signed payload. This is the part that fails constantly — DNS hiccups, TLS handshakes, 500s, timeouts, integrators redeploying their server at exactly the wrong moment. Delivery attempts are logged separately from events, since one event can generate many attempts across many subscribers.

**Delivery guarantee.** You promise **at-least-once**, never exactly-once. This single word is the load-bearing design decision of the whole Part, and it's worth sitting with why. If you send a request and get no response — a timeout, a connection reset — you cannot distinguish "the receiver never got it" from "the receiver got it, processed it, and the *response* got lost." The only safe move is to retry. Retrying means the receiver might get the same event twice. So the honest, buildable guarantee is at-least-once delivery plus an **idempotency key** — a stable, unique event ID on every payload — and you push deduplication to the one party who can actually do it cheaply: the receiver, who checks "have I seen this event ID before?" That ID isn't decoration, it's the mechanism that makes the entire guarantee work.

Two things new builders consistently get wrong. First: delivering the webhook *synchronously*, inline with the triggering request. If you call `POST subscriber_url` directly inside your checkout handler, that integrator's downtime becomes your downtime — your checkout latency and reliability become hostage to some third-party server you don't control. Always write the event, commit, return to your caller, and let a background worker handle delivery afterward, fully decoupled. Second: chasing "exactly-once." It isn't achievable over a network with retries — design for at-least-once from day one, because retrofitting dedup semantics onto integrators who already built assuming exactly-once is a genuinely painful migration for everyone.

**Signing** proves the request came from you and wasn't forged by anyone who guessed the webhook URL. You sign every payload with a secret unique to that subscription and send the signature as a header — an HMAC over a timestamp plus the *raw* request body, computed with the subscription's signing secret. Including the timestamp lets the receiver reject old, replayed requests. Signing the raw bytes rather than a re-serialized version avoids the classic bug where whitespace or key-ordering differences silently break signature verification for reasons that have nothing to do with security.

**Retry policy** balances "give them a real chance to recover" against "don't hammer a dead endpoint forever." The standard shape is bounded exponential backoff — waits that grow, e.g. 1 minute, 5 minutes, 30 minutes, 2 hours — with a max attempt count or a max total retry window (commonly 24-72 hours), after which the event is marked permanently failed and surfaced to the integrator somewhere they'll actually see it, not silently dropped. A **5xx or timeout** from the subscriber means "I'm having a bad moment, try again" — exactly what backoff exists for. A **4xx** (other than 429) usually means "this request is permanently wrong for me" — e.g. they returned 410 Gone because they deleted the endpoint — and retrying that forever wastes effort on both sides. A **429** from the subscriber means *they're* asking you to slow down — respect it, back off harder than your default schedule.

**Fan-out** is the last piece: a single event might need to go to every app subscribed to that event type for that account. Delivery attempts are tracked per-(event, subscription) pair, not per-event, and one slow or failing subscriber must never block or delay delivery to the others — the same per-integrator isolation principle from Part 7's noisy-neighbor problem, applied to your outbound delivery infrastructure this time.

### Worked example

```
POST /hooks/mysaas HTTP/1.1
Content-Type: application/json
X-YourPlatform-Signature: t=1737830000,v1=5257a869e7ecebeda32affa62cdca...
X-YourPlatform-Event-Id: evt_01HZY8K3QW9F7X2N4M6P8R1T5V
X-YourPlatform-Event-Type: order.shipped

{"id":"evt_01HZY8K3QW9F7X2N4M6P8R1T5V","type":"order.shipped","data":{...}}
```

The event's journey: your order-update handler updates order status and inserts an event row in one transaction, commits, and returns to the caller immediately — the caller never waits on delivery. A background worker dequeues the pending event, looks up live subscriptions for `order.shipped`, and POSTs the signed payload. On a `2xx` within the timeout, it's marked delivered. On a timeout, 5xx, or connection error, it's marked failed and scheduled for retry with the same event ID, using bounded exponential backoff, until either a successful delivery or the retry window is exhausted — at which point it enters a terminal failed-exhausted state, visible in the integrator's dashboard, with a manual redelivery button so a bug on their end doesn't require a support ticket to recover from.

### Check yourself

1. Why is "exactly-once" delivery not achievable over a network with retries, and what do you build instead?
2. Why must webhook delivery be decoupled from the request that triggered the underlying event?
3. Why shouldn't integrators rely on webhooks arriving in the same order the underlying events occurred?

*(Self-check: (1) you can't distinguish "the receiver never got the request" from "the receiver got it and processed it, but the response was lost" — both look identical, a timeout, to the sender. Retrying is the only safe response to that ambiguity, which means duplicates are possible; you build at-least-once delivery with a stable event ID and let the receiver deduplicate using that ID. (2) delivering inline makes your API's latency and reliability hostage to a third-party server you don't control — write the event durably in the same transaction as the state change, return to the caller immediately, and let a background worker handle delivery and retries. (3) retries can cause a later event to be delivered successfully before an earlier event still working through its retry schedule, so delivery order isn't event order unless you explicitly design and promise an ordering guarantee — most platforms don't. Integrators should use a timestamp or sequence field in the payload, not arrival order.)*

---

## Part 9 — Developer Experience

**Handle:** *"The API is the engine; docs, SDKs, and a sandbox are the whole car."*

### The mechanism

By this point in the course you've built a well-designed public contract, keys and rotation that keep it safe, OAuth for third-party apps, scopes that keep access narrow, quotas that keep it fair, and webhooks that push events out instead of forcing integrators to poll. The API itself is done. Almost nobody will succeed with it anyway — not because the API is bad, but because the API is not the product. The product is the experience of going from "I want to integrate with this" to "my code just did the thing" without ever needing to ask you a question. That experience is **developer experience**, or **DX**, and it lives entirely in the layer around the API: the docs someone reads first, the sandbox they test against, the SDK that hides your HTTP quirks, the quickstart that gets them a working call in minutes, and the changelog that tells them what changed before it silently breaks their integration.

The number that best predicts whether someone finishes integrating or bounces to a competitor is **time-to-first-call (TTFC)**: the minutes between "I found your docs" and "I got a real, successful response from your API." Everything in this Part exists to shrink TTFC without you personally being in the loop for each individual developer — because you cannot pair-program with every integrator. The docs, sandbox, SDKs, and quickstart have to do the explaining for you, at 2am, to someone whose first language may not be yours, who has never talked to anyone on your team, and who is going to make assumptions about how your API works based on partial reading. Your job is to make the correct assumption also the easy one.

Five pieces work together as a single system:

**The sandbox** — a separate, consequence-free environment. Test API keys from Part 3 point here. Critically, a sandbox that starts empty is nearly useless: a developer's first move is `GET /customers`, and if it returns `[]`, they've learned nothing about your data shapes, pagination, or edge cases. A **seeded** sandbox — pre-populated with realistic sample data covering the interesting cases (a customer with no orders, one with a failed payment, one with a cancelled subscription) — lets someone explore your API's real shape before writing a line of code that creates anything.

**SDKs (client libraries)** — thin, language-specific wrappers that turn "construct a request, set headers, serialize JSON, handle retries, parse errors" into a native function call. Not a different API — the same API with the friction sanded off. Handled well, an SDK also encodes your best practices (retrying 429s with backoff from Part 7, verifying webhook signatures from Part 8, refreshing OAuth tokens from Part 5) so integrators get those for free instead of getting them wrong.

**Reference docs** — the exhaustive, structural description of every endpoint, parameter, field, error code. Not where people start — where they go when they already know roughly what they want and need the precise contract. Best generated from an OpenAPI/Swagger spec so they can never silently drift from reality; docs that lie are worse than no docs, because they cost the integrator the time of trusting them first.

**The quickstart** — a single, short, opinionated path: "do exactly these five things in this order and you'll have a working integration." Not comprehensive, aimed squarely at the first five minutes. Its job is to produce one early win, because a developer who has made one real successful call will push through friction later; one still failing on step one after twenty minutes will leave.

**The changelog** — the dated record of what changed and whether it's breaking. This is what lets an integrator trust you enough to build against you at all, because it's how they find out about a change *before* it silently breaks their production system. It's the connective tissue to Part 10: a versioning policy is a promise, and the changelog is where you keep it visible.

These five aren't independent features you build once — they're a system where each part reduces the burden the others carry. A great quickstart plus a seeded sandbox means the reference docs only need to be *correct*, not *persuasive*. A great SDK means the reference docs' HTTP-level detail matters less because most people never touch it directly. Skimp on any one piece and the burden shifts onto the others — and eventually onto your support inbox.

### Worked example

A team runs a DX audit and finds: their sandbox exists but starts empty (high TTFC impact — first call teaches nothing); there's no quickstart, just reference docs (high impact — no single path to first success); reference docs are hand-written and four months stale (medium impact, drift risk); no SDKs exist (medium impact, raises the floor for every integrator); changelog is ad hoc Slack announcements (medium impact, trust/breakage risk); and TTFC itself isn't even measured, which blocks knowing whether any of the above fixes actually help. They fix in priority order: seed the sandbox with five representative records including one error case, first — before writing a single new doc page. Then write and time a single-goal quickstart cold, on a machine with none of their own tooling, stopwatch running; if it takes more than about 10 minutes or requires skipping a step because "that part's obvious," it's not done. Then generate reference docs from their OpenAPI spec instead of hand-maintaining a separate page. Then ship a hand-tuned SDK for their top two integrator languages — determined from actual sales/support conversations, not a guess — rather than an auto-generated stub in twelve languages nobody uses. Every support ticket that asks "how do I..." or "why did this fail..." gets routed back as a DX bug report: three people asking the same question isn't three tickets, it's one missing sentence in the quickstart or one missing sample-data case in the sandbox.

### Check yourself

1. Why does an empty sandbox fail at its actual job, even though it's technically safe and consequence-free?
2. What's the difference in purpose between a quickstart and reference docs — why do you need both instead of just a very good reference doc?
3. Why is time-to-first-call a better thing to optimize for than "docs completeness"?

*(Self-check: (1) a sandbox's job isn't just safety, it's teaching the shape of the API — realistic responses, pagination, edge cases like errors and empty states. An empty sandbox is safe but teaches nothing, so the developer ends up doing that discovery in production instead, exactly the risk the sandbox was supposed to remove. (2) a quickstart gets a stranger to one real success fast by picking a single opinionated path and hiding everything else; reference docs describe every option exhaustively for someone who already knows roughly what they're doing. A perfect reference doc still fails a brand-new developer because it presents everything at once with no path through it — a different job than the quickstart does. (3) docs completeness is easy to inflate — more pages, more words — without actually helping anyone get started, and it doesn't tell you whether developers are succeeding. TTFC is an outcome metric that directly measures whether the thing you actually care about — developers succeeding quickly — is happening, and it's measurable, so you can tell whether a given DX investment actually helped.)*

---

## Part 10 — Versioning & the Long Game

**Handle:** *"Every endpoint you ship is a promise you can't take back — plan how you'll break it."*

### The mechanism

Every other Part in this course taught you how to build a good door into your system: a clean contract, credentials, scopes, limits, webhooks, docs. This Part is about what happens after strangers walk through that door and start living in the house. Internal code has one property that makes change easy: you can find every caller — grep the monorepo, see every call site, fix them, ship. A public API destroys that property on purpose, which was the whole point of Part 1's "one-way door": letting strangers integrate without asking permission. That means you can never again see every caller. Some integrator wired your API into a script four years ago; the person who wrote it left the company; it still runs every night at 3am, pulling data your business depends on them trusting.

Versioning and deprecation are the discipline of changing a system you can't fully see the users of, without breaking the ones you can't see. It's not a technical problem first, it's a **governance** problem. The technical mechanisms — a version header, a sunset date, a changelog entry — are cheap. The hard part is deciding, as an organization, what you owe the people who built on you, and holding that line for years after the engineer who made the promise has moved to a different team. This Part is aimed at the platform owner deciding policy — what counts as breaking, how long a deprecated version stays alive, who gets told and how, how much of the org's future roadmap gets mortgaged to old commitments — not at an individual integrator interacting with one mechanism.

**A version is a compatibility promise, not a release label.** Internally, "version 2.3.1 of the billing service" might just mean "whatever's currently deployed." Externally, "API v2" means "this shape, these fields, these semantics, until we tell you otherwise, with enough notice to migrate." The number is a contract boundary.

**Breaking vs. non-breaking is a strict definitional line, not a judgment call**, or every engineer draws it differently and integrators get bitten by "safe" changes that weren't. Non-breaking, roughly: adding an optional response field, adding a new endpoint, adding an optional request parameter with a sensible default, loosening a validation rule. Breaking: removing or renaming a field, changing a field's type or meaning, changing a field from optional to required, changing default behavior, tightening validation, changing error/status codes for existing conditions, changing pagination behavior or sort order — anything an integrator could be silently depending on. That last category is where teams get burned: sort order that was never contractually promised but has held stable for two years is, in practice, part of the contract per Hyrum's Law from Part 1. **What you document is what you promise; what integrators observe is what they build against.** Undocumented does not mean safe to change.

Three versioning mechanisms, and you don't need a fourth: **URI versioning** (`/v1/orders`, `/v2/orders`) — highly visible, cache-friendly, trivial to see what you're pinned to, but implies whole-resource-tree versions bump together, encouraging big-bang jumps. **Header versioning** (`Api-Version: 2`) — keeps URIs stable, allows finer-grained versioning, but is invisible in a browser bar and easy for an integrator to forget, so the unset default becomes a silent trap. **Media-type versioning** (`Accept: application/vnd.yourapi.v2+json`) — most "correct" from a REST-purist standpoint, least used in practice because it's unfamiliar and painful to test with a browser or curl. **Date-based versioning** deserves special mention: it lets you ship a breaking change to *new* integrators immediately while existing ones stay pinned to the version they first integrated against, without you ever formally "cutting v3" — each account defaults to the version live on their signup date, and can opt into a newer date via header. This trades a single global deprecation clock for a rolling one; you still eventually retire old dates, just with more in flight at once.

**Deprecation is a lifecycle, not an announcement.** "We're deprecating v1" is a wish, not a plan. The real stages, each with an exit criterion: **Current** (actively developed) → **Deprecated** (successor ships, sunset date announced, still fully functional) → **Sunset warning** (sunset date approaches, automated *and* direct outreach to active callers) → **Retired** (requests rejected, pointed at the new version and a migration guide). The stage most often skipped is Sunset Warning — actively finding the accounts still calling the deprecated version from your own access logs and telling *them specifically*, not just posting a changelog entry nobody proactively reads. A changelog post is necessary but not sufficient; a targeted email to the 40 accounts still sending `Api-Version: 1` requests, sent to the account owner, is what actually moves migration.

**The backward-compatibility commitment is a business decision disguised as an engineering one.** There's no universally correct support-window length — it trades integrator trust (long windows = safe to build on us) against engineering cost (every supported version is code paths, test suites, on-call surface maintained forever). What matters is that the commitment is *written down and honored*, not that it's any particular length. A short, reliably-honored window builds more trust than a long window you blow through under pressure. The worst position: publishing "12 months" and quietly extending v1 because one large customer complained — now every integrator on every version has learned your dates are theater, and future deprecations get ignored until you actually break them.

**Never ship a breaking change silently, even to fix a bug.** If existing behavior was wrong but integrators rely on it, fixing it *is* breaking from their point of view, and goes through the same version-bump process as any other breaking change, no matter how much you want to just patch it in place because "it was always a bug."

The highest-leverage engineering investment in this entire lesson: when a breaking change is needed, design a **compatibility shim** — a translation layer that serves old-version requests using new-version logic — instead of maintaining full parallel implementations. It turns "N supported versions" from "N codebases, each showing up in every incident's scope" into "one current implementation plus N thin adapters." Ship the new version alongside the old one, never a hard cutover; both must be live and correct simultaneously for the entire deprecation window. Retire only after confirming zero traffic for a safety window past the sunset date.

### Worked example

An API's published policy: URI versioning, whole-API granularity. Current version `v2`; `v1` is deprecated, sunset 2027-01-15. Breaking changes get a minimum of 6 months' notice; deprecated versions get a minimum 12-month support window, measured from the day active callers of the affected version are emailed — not from the changelog post date. When `v3` design work starts, engineering first designs the compatibility shim that lets `v1` and `v2` requests both be served by `v3`'s internal logic, rather than standing up three parallel codebases. On the deprecation date for `v1`, the team's access logs already answer "which accounts are still on v1" — that query was built *before* the policy doc was written, not after. Those accounts get a direct email at announcement, again at 6 weeks before sunset, and again at 1 week before sunset. On sunset day, `v1` requests get rejected with a clear error pointing at the `v3` migration guide (not a bare 404), and the shim is removed only after the team confirms zero `v1` traffic for a safety window.

### Check yourself

1. Why is Hyrum's Law a stronger argument for what you must treat as a compatibility promise than your own API documentation is?
2. A teammate wants to skip the sunset-warning outreach step because "we already posted it in the changelog three months ago." What's wrong with relying on that alone?
3. Your team ships a bug fix that changes a response field from always-present to sometimes-null. Is that breaking under this Part's definitions? Does it matter that the change fixed a real bug?

*(Self-check: (1) documentation states intent; Hyrum's Law says usage creates obligation regardless of intent. With enough integrators, any stable observable behavior — documented or not — becomes something someone's code depends on, so the real contract is "everything integrators can currently observe," not "everything we wrote down." (2) a changelog is read reactively, when something already broke, not proactively months before a deadline. Without direct outreach to accounts still showing traffic on the deprecated version, you have no signal on who's actually at risk and no lever to move stragglers before the sunset date arrives. (3) yes, it's breaking — whether the old behavior was a bug is irrelevant to whether integrators built against it; if code depended on the field always being present, this change can crash or corrupt their integration. It ships as a new version with notice, not a silent patch, regardless of the underlying motivation being a legitimate fix.)*

---

## Closing the loop: how the ten Parts fit together

Part 1 established that publishing is irreversible and your customers are invisible — everything after it is a technique for managing that fact without going insane. Part 2 turned that mindset into an actual surface: nouns, opaque IDs, cursors, a hard line between contract fields and internal fields. Parts 3 and 4 gave that surface a credential a machine can hold — issued, hashed, prefixed, and built to survive the leak that will eventually happen. Parts 5 and 6 gave it a second, more careful credential for when the caller is a third-party app acting on a specific human's behalf, narrowed to exactly the room that human agreed to open. Part 7 protected the shared resource itself from any one integrator, honest or not. Part 8 flipped the direction, so integrators stop having to ask you for news and start getting told. Part 9 wrapped the whole thing in the product that actually gets it adopted — because a correct API nobody can figure out how to use might as well not exist. And Part 10 is the closing argument: every one of those nine decisions is a promise, version, and policy question you'll be answering for as long as the API stays public, which — per Part 1 — is functionally forever, once the first stranger integrates.
