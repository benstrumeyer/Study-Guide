Customer Facing Integrations. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/high-level-lesson.md)
5. [Platform Mindset](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/lessons/L01-platform-mindset.md)
6. [Designing The Public Contract](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/lessons/L02-designing-the-public-contract.md)
7. [Api Keys](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/lessons/L03-api-keys.md)
8. [Secret Rotation](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/lessons/L04-secret-rotation.md)
9. [Oauth App Model](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/lessons/L05-oauth-app-model.md)
10. [Scopes And Least Privilege](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/lessons/L06-scopes-and-least-privilege.md)
11. [Limits And Quotas](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/lessons/L07-limits-and-quotas.md)
12. [Webhooks Out](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/lessons/L08-webhooks-out.md)
13. [Developer Experience](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/lessons/L09-developer-experience.md)
14. [Versioning And The Long Game](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/lessons/L10-versioning-and-the-long-game.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/customer-facing-integrations/dictionary.md)


Part 1. Index.

Customer Facing Integrations.
Selling your product as a platform.

A 10 rung ladder from beginner to mastery.
Rate yourself
The route up (concepts)
Dictionary
High level lesson (mobile mini course)

Lessons.


Part 2. Rubric.

Customer Facing Integrations, Rate Yourself 1 10.

Find the highest level where every descriptor is honestly true of you. That is your rung. The descriptors are behavioral: "you can do X without looking it up," not "you have heard of X." Grade on what you could ship, defend in a design review, or debug on call today, not on vibes.

Level 1, Platform mindset.
You can explain how a public API differs from an internal one, and why publishing an endpoint is a one way door.
You understand that your callers are invisible customers you cannot ping, migrate, or phone when something changes.
You can say, in a sentence, why "we'll just fix it later" is far more expensive once outsiders depend on you.

Level 2, The public contract.
You can design a small resource oriented API surface, URLs, identifiers, pagination, that a stranger could use without asking you questions.
You know which internal details to hide and why leaking them creates promises you didn't mean to make.
You can point to at least two design choices that make a future change easier vs harder to ship without breaking anyone.

Level 3, API keys.
You can explain what an API key is, how it rides on a request, and why it's a program's password rather than a person's.
You can describe issuing live vs test keys, prefixing them, and storing only a hash of the secret, and say why you store the hash.
You can reason about what an attacker does with a leaked key, and why keys must be individually revocable.

Level 4, Secret rotation.
You can walk through rotating a key with zero downtime using overlapping active credentials, without looking it up.
You can name the common places secrets leak (git history, logs, chat) and what leaked credential scanning + auto revoke buys you.
You can design a credential lifecycle, issue, rotate, revoke, expire, instead of treating a key as forever.

Level 5, The OAuth app model.
You can explain when you need OAuth instead of an API key: a third party app acting on a user's behalf.
You can trace the authorization code flow, client ID/secret, redirect, consent, code, access + refresh tokens, end to end.
You can articulate why the consent screen exists and what "delegated access" means to the user granting it.

Level 6, Scopes and least privilege.
You can design a scope set that lets an integrator ask for exactly the access it needs and no more.
You can explain why a broad "god token" is a liability for both you and the integrator, and how incremental authorization reduces it.
You can map a stated integration use case to a minimal set of scopes and defend where you drew the line.

Level 7, Limits and quotas.
You can explain why a public API needs per app and per key limits, and how one integrator's for loop can starve everyone else.
You can map rate limits and quotas to plan tiers and return a correct 429 with Retry After as part of the contract.
You can reason about where public API limiting differs from internal limiting (see the Rate Limiting & Quotas guide), fairness across untrusted tenants, not just protecting the box.

Level 8, Webhooks out.
You can explain why polling doesn't scale for integrators and when to push events instead (see the Webhooks guide, provider side).
You can describe modeling subscriptions, signing payloads, and committing to at least once delivery on the sending side.
You can say what "at least once" forces the integrator to build, and why that's an honest contract rather than a bug.

Level 9, Developer experience.
You can list what an integrator needs to succeed, sandbox with seed data, SDKs, reference docs, quickstart, changelog, and why each one lowers your support load.
You can explain why a sandbox environment is a hard product requirement, not a nicety, for anyone selling a platform.
You treat time to first successful call as a real metric and can name two things that shorten it.

Level 10, Versioning and the long game.
You can write a versioning policy, what counts as breaking, how versions are selected, how long old ones live, that the org can actually honor.
You can design a full deprecation lifecycle: announce, Sunset header, migration window, removal, with communication at each step.
You can weigh the ongoing support, on call, and backward compatibility burden of a public API against its business value, and argue for or against having one at all in front of both engineering and product.


Part 3. Concepts.

Customer Facing Integrations, The Route Up.

Selling your product as a platform. This ladder climbs from "why would we ever let outsiders call our code" to "I own the versioning policy, the deprecation lifecycle, and the decision of whether we should have a public API at all." It builds the surface in order: first the mindset and the contract (rungs 1 2), then how you authenticate machines (3 4), how you authorize third party apps (5 6), how you protect and complete the surface (7 8), and finally how you make it usable (9) and live with it forever (10). Each rung assumes only the ones below it. The Handle is the one line mental model to carry up the ladder.

Rung 1, Platform Mindset.

Concept cluster: Internal API vs public API as product; the shift from "endpoints we control" to "promises strangers depend on"; why publishing is one way; who your invisible integrator customers are and why you can never call them back.
Handle: "A public API is a product whose customers you'll never meet and can never call back."
Lesson becomes

Rung 2, The Public Contract.

Concept cluster: Designing the API surface for strangers; resource and URL design; stable identifiers; consistency, predictability, pagination; what to expose vs keep private; designing now for the evolution you'll need later.
Handle: "You're designing a UI, the users just happen to be code."
Lesson becomes

Rung 3, API Keys.

Concept cluster: The simplest credential; issuing keys; live vs test keys; key prefixes; storing only a hash of the secret; machine to machine (first party) access; how a key rides on a request.
Handle: "A key is a password for a program: long, secret, and revocable."
Lesson becomes

Rung 4, Secret Rotation.

Concept cluster: Keys leak, in git, in logs, in Slack; the credential lifecycle; overlapping active keys for zero downtime rotation; revocation; expiry; leaked credential scanning and auto revoke.
Handle: "Assume every key leaks; the only question is whether you can swap it without downtime."
Lesson becomes

Rung 5, The OAuth App Model.

Concept cluster: When the caller is a third party app acting on your user's behalf, not the user's own key; OAuth app registration; client ID and secret; the authorization code flow; consent screens; access vs refresh tokens; three legged delegated access.
Handle: "API keys are 'this is me'; OAuth is 'this app may act as me.'"
Lesson becomes

Rung 6, Scopes & Least Privilege.

Concept cluster: Granular permissions for integrators; scopes on tokens; consent granularity; least privilege as the default; incremental authorization; why a god token is a liability for you and the integrator both.
Handle: "Ask for the keys to one room, not the whole building."
Lesson becomes

Rung 7, Limits & Quotas.

Concept cluster: Rate limits and quotas for a public API; per app and per key fairness so one integrator can't starve the rest; mapping limits to plan tiers; 429s and Retry After as a contract. Cross links the Rate Limiting & Quotas guide.
Handle: "Every integrator is a stranger with a for loop, cap them before they cap you."
Lesson becomes

Rung 8, Webhooks Out.

Concept cluster: The outbound half of the platform, pushing events to integrators so they stop polling; webhook subscriptions; signed payloads; at least once delivery as your commitment. Cross links the Webhooks guide (provider side).
Handle: "Don't make them poll for news, call them when it happens."
Lesson becomes

Rung 9, Developer Experience.

Concept cluster: The product wrapped around the API, a sandbox environment with seed data; SDKs in the languages integrators actually use; reference docs and quickstarts; a changelog integrators can subscribe to; time to first successful call as the metric that matters.
Handle: "The API is the engine; docs, SDKs, and a sandbox are the whole car."
Lesson becomes

Rung 10, Versioning & the Long Game.

Concept cluster: The architect view, a versioning policy you can live with; breaking vs non breaking changes; the deprecation lifecycle (announce, Sunset header, migrate, remove); backward compatibility commitments; the ongoing support and on call burden of a public API; the org decision of whether to have one at all.
Handle: "Every endpoint you ship is a promise you can't take back, plan how you'll break it."
Lesson becomes


Part 4. High Level Lesson.

Customer Facing Integrations, The Complete Mini Course.
Standalone voice Q&A companion. This single file carries the whole ladder, Platform Mindset through Versioning & the Long Game, in enough depth to hold a real bidirectional conversation about it without any other file open. Read it once top to bottom, then use it as the shared context for a spoken back and forth: ask "explain the OAuth part again slower," or "quiz me on rung 7," or "why does rung 3 store a hash instead of the key," and the answer should already be sitting in here.

How to use this file in a voice conversation.

Treat each of the ten Parts below as one sitting. Read a Part, then talk it through out loud, restate the Handle in your own words, walk the worked example without looking, and only then check yourself against the quiz at the end of that Part. If you get a quiz question wrong, that's a signal to re read the mechanism section for that Part, not to memorize the answer and move on. The Parts build on each other in order, Part 3 assumes you already have Part 2's vocabulary (resources, identifiers, contract fields), Part 5 assumes Part 3's credential vocabulary (bearer, hash, revoke), and so on, so if a later Part feels confusing, the fix is usually to go back one or two Parts, not forward.

Part 1, Platform Mindset.

Handle: "A public API is a product whose customers you'll never meet and can never call back."

The mechanism.

Start with the ordinary case: you build a feature for your own frontend. You know every caller, it's your own team's code, sitting in the same repo or at worst the same monorepo. If you rename a field, you grep for every call site, fix them, and ship. If something breaks, a teammate messages you before lunch. This loop, change, break, notice, fix, is fast, cheap, and forgiving, because the set of callers is small, known, and reachable.

A public API destroys every part of that loop at once. The moment you publish an endpoint at a URL strangers can reach, your callers become an open set. You don't know how many there are. You don't know what they built, how deeply their business depends on it, or whether the engineer who wrote the integration still works at their company. They're not in your Slack. They didn't file a ticket saying "hey, I'm hitting every night at 2am as part of a billing reconciliation job." You find out they exist only when you change something and their system quietly starts failing, sometimes days or weeks later, when someone on their end finally notices the reports stopped generating, or the sync silently stopped syncing.

Two properties compound to make this categorically different from internal work, and they feed each other:

Invisible customers. You cannot enumerate them, cannot contact them, and usually cannot even reliably observe them. Low traffic on an endpoint in your own metrics does not mean low risk, the integrator with the fewest calls per day can be the one with the highest blast radius, because a monthly billing reconciliation job that runs once and matters enormously looks, in a traffic graph, identical to an abandoned integration nobody cares about. You cannot distinguish the two from the outside.

One way doors. Internally, a bad decision costs you a refactor, expensive, maybe embarrassing, but bounded. Publicly, a bad decision costs you a multi quarter deprecation project, or it costs you forever if you never manage to walk it back. Every field you add, every behavior you don't explicitly reserve the right to change, becomes something somebody, somewhere, will eventually depend on, including behavior you never intended to promise. This is Hyrum's Law: with enough consumers of an API, it does not matter what your documentation says you promised; all observable behavior of the system will eventually be depended upon by somebody. If your API happens to return an array in a particular order purely as an artifact of your current implementation, and that order holds steady for two years, some integrator's code will eventually assume that order is guaranteed, not because you told them to, but because it never changed, so why wouldn't they? You "optimize" the underlying query, the order shifts, and from their side, you broke a promise. You never wrote that promise down. It doesn't matter. It was still a promise, functionally, because they built on it.

Because you can't see your customers, you can't warn them individually before a change. Because every change is a one way door, you can't safely guess who's affected and skip the warning. The only way out of this bind is to treat the API surface itself, not your internal implementation, the surface a stranger sees, as the actual product, and to design and change it with the discipline you'd apply to a legal document, not a code file you can quietly patch.

This reframes the entire job. Designing a public API is not "take the internal model and expose it over HTTP." It's product design for a customer segment that gives you almost no real time feedback and communicates almost exclusively through two channels: silence (it's working, or nobody's using it, you can't tell which) and breakage (it stopped working, and now you find out, usually publicly, sometimes on a forum where "this company doesn't respect its API" gets typed by someone frustrated at 11pm). Your job is to make the correct usage of your API easy, and the wrong assumptions hard to accidentally form, because you will not be in the room to correct anyone when they get it wrong.

Worked example.

Your team ships a debug info object on API responses "just for a couple weeks while we investigate a data quality issue." Three weeks pass, the investigation wraps up, and someone finally goes to remove the field. It turns out a customer's finance team built a nightly script that reads debug info.raw batch id to reconcile against their own internal ledger, nobody at your company knew, because nobody asked permission, because the field was reachable and therefore usable. Removing it breaks their reconciliation silently, on a schedule you don't control, discovered by them days later. The lesson isn't "that specific field was a mistake", it's that there is no such thing as a temporary public field. If it's reachable, it will get built on, and "temporary" becomes "load bearing" the moment the first integrator ships against it. The fix, in hindsight, was either: don't expose it at all (log it server side, keep it out of the public response), or expose it behind a clearly marked, explicitly disclaimed unstable namespace that says outright "this may disappear without notice", which changes almost nothing about integrator behavior in practice (people build on beta fields constantly) but at least gives you political and legal cover when you pull it.

Check yourself.
Why is "nobody's complained about this endpoint, so traffic on it is probably safe to remove" an unreliable signal?
Explain Hyrum's Law in your own words, with an example that isn't the one used above.
What's the practical difference between "documented as stable" and "technically observable" in a public API response, and why does an integrator's behavior track the second one, not the first?

(Self check, don't skip ahead: (1) low visible traffic doesn't mean low real usage, your metrics might not capture the caller, or the caller might hit the endpoint rarely but critically, like a monthly job; silence in your dashboard isn't silence from every real user, it's just silence from the ones who haven't been hurt yet. (2) any reasonable example works, the core shape is "an implementation detail that was never promised becomes depended on purely because it stayed stable long enough that people stopped questioning it." (3) documented as stable is what you've explicitly committed to maintain; technically observable is everything a caller can actually see or infer, whether you meant to promise it or not, and per Hyrum's Law, integrators build on what they can see, not on what your docs say they're allowed to see, so your real contract is bigger than your written one.)

Part 2, The Public Contract.

Handle: "You're designing a UI, the users just happen to be code."

The mechanism.

A conversation tolerates ambiguity. You can say "the recent ones" to a teammate and they ask "recent as in today, or this week?" and you clarify in five seconds. A contract cannot do that, it has to spell out exactly what "recent" means, in writing, in advance, because nobody is going to be in the room when it's read months or years later. Your internal endpoints are conversations: you and the frontend team share a Slack channel, and when something's unclear, someone asks. Your public API is a contract: the people reading it are strangers you'll never meet, writing code you'll never review, deployed on a timeline you don't control. Ambiguity in a contract doesn't get resolved by a question, it gets resolved independently, differently, by every integrator who reads it, and you find out you had three different interpretations live in production when you try to change something and three different things break in three different ways.

This lesson is about the actual clauses of that contract, and three of them carry almost all the weight.

Resources over actions. Internal APIs often grow around procedures. That's tolerable when the only caller is your own frontend, written by someone who can read your backend source or walk over and ask a question. It's a disaster for a stranger, because a verb shaped API has no shared grammar, every endpoint is its own one off dialect that has to be learned individually, from scratch, with no way to generalize from one endpoint to the next. A resource shaped API, nouns, with a small, fixed set of things you do to any noun (list, fetch, create, update, delete), means an integrator who reads one endpoint's docs can correctly guess the shape of every other endpoint. That guessability is the entire point: it's what lets someone build against your API from a single example, without ever filing a support ticket.

Identifiers as promises. An ID is the one piece of data a caller is guaranteed to persist somewhere outside your system, their own database, their logs, a script running unattended for years. That makes an ID format one of the most durable commitments you will ever make, whether you intended it to be or not. Hand out sequential integers  and you've told the world three things you probably didn't mean to say: roughly how many orders exist, that order 4820 probably exists too and can likely be enumerated, and that IDs are guessable well enough to be worth trying against. Opaque, type prefixed, randomly generated identifiers (ord 9f8c2a.) leak none of that, and the prefix is free documentation, since anyone staring at a raw ID in a log file instantly knows what kind of object it names. The other identifier promise is permanence: once an ID is issued, it has to keep resolving to the same object forever, or to an unambiguous "this is gone" response, you cannot reach into a stranger's codebase and update what they already persisted.

Pagination as the shape of "many." Every list endpoint eventually returns more than fits in one response, and how you signal "there's more" is a contract decision, not an implementation footnote. Offset based pagination  reads intuitively but silently corrupts under concurrent writes: insert a row while someone's paging through, and they'll either see an item twice or skip one entirely, with no error, no warning, they'll just have a wrong total and never know why. Cursor based pagination  is stable under mutation because the cursor anchors to a specific item's identity, not a numeric position, so an insert elsewhere in the collection doesn't shift what the cursor points at. For a public API where you can't control the client and can't guarantee anyone will notice silent data corruption, cursors are almost always the right default.

Underneath all three sits one discipline: decide, explicitly and in writing, what's part of the contract and what's an implementation detail, and make that line visible in the response itself, not just in an internal doc. Fields you return are contract. Fields you don't return are free to change later. The trap is the unmarked middle ground: internal fields that leak into a response "because the object happened to have them," with nobody deciding on purpose. Once a field is visible, per Hyrum's Law from Part 1, someone will build on it whether or not you documented it as safe to depend on. Hiding a field costs nothing. Un hiding a field you shipped by accident is a multi quarter project.

Worked example.

A team designs an invoices resource. They pick inv + 24 random base62 characters as the ID format (opaque, unguessable, self documenting via the prefix) instead of their database's native auto increment integer. They draw a hard line on fields: id, status, amount due, currency, customer id, created at are returned and promised, every one of them is now a contract field they'll maintain or formally deprecate. internal risk score (a fraud model output that changes shape whenever the model changes) and billing engine batch id (an implementation detail of the job that generated the invoice) are deliberately not returned, because exposing them would silently make an internal implementation detail into a public promise. They pick cursor based pagination as the house style for every list endpoint, not just this one, so an integrator who writes one pagination helper against can reuse it unmodified against. They also design one consistent error envelope, used identically across every endpoint, so a stranger's error handling code never has to branch on which resource failed.

Check yourself.
Why is a sequential integer ID worse for a public API than an opaque, prefixed ID, even if your internal database genuinely uses sequential integers as primary keys?
What specifically goes wrong with offset based pagination under concurrent writes, and why does anchoring to a cursor avoid it?
A teammate proposes "let's just return the whole database row, it's easier, and we'll tell people in the docs which fields to ignore." What's the actual flaw in that plan?

(Self check: (1) sequential IDs leak information you didn't mean to share, roughly how many records exist, that neighboring IDs probably exist too, and invite enumeration/guessing; they also weld your public contract to your internal storage strategy, so an internal primary key change becomes a public breaking change. An opaque ID decouples the two completely. (2) offset pagination identifies a page by position, "skip N, take M." An insert or delete before the current position shifts every later page, so the client silently sees a duplicate or misses a row, with no error. A cursor anchors to a specific item's identity, so insertions/deletions elsewhere don't move what it points at. (3) every field in a response becomes something some integrator depends on, whether or not the docs say to ignore it, "please ignore this field" is not an enforceable contract, only "we never sent it" is. It also silently makes your internal schema part of your public API, so a harmless internal refactor becomes a breaking change you didn't budget for.)

Part 3, API Keys.

Handle: "A key is a password for a program: long, secret, and revocable."

The mechanism.

An API key is a password with no username attached, handed to a program instead of a person. That single fact explains nearly every design decision in this Part. Because there's no username riding alongside it, the key itself has to carry identity, which is why you prefix and structure it. Because it's handed to a program, it usually ends up living in a config file, an environment variable, or a CI secret store, all of which leak more often and more mundanely than a human's memory does, which is why you never store the key in a form you could hand back to an attacker. And because programs run in different environments (a laptop, staging, production), you need a way to say "this key is only allowed to touch fake data" versus "this key can charge real cards", which is why live and test keys are a first class distinction baked into the credential, not a naming convention someone made up once and hoped everyone would follow.

An API key is a bearer credential: whoever presents it gets whatever access it grants, with no additional proof of identity required. That's the entire trust model, and it's worth sitting with how thin it actually is compared to the alternatives. A password usually rides alongside a username and often a second factor. An OAuth access token (Part 5) rides inside a signed envelope with an expiry and a negotiated scope. An API key is typically just a long random string sent in a header on every request, and if someone else has the string, as far as your server is concerned, they are your integrator. This thinness is a feature, not an oversight: there's no handshake, no redirect dance, no refresh flow. A developer pastes a string into a config file and starts making requests. That's why API keys remain the right permanent choice for machine to machine integrations with no human user to authenticate on behalf of, a billing cron job doesn't need OAuth, it needs a key.

Given that thinness, three design moves absorb almost all the risk.

Prefixing. A raw random string tells you nothing on sight, test or live? Which product issued it? Should a secret scanner even flag it? Compare f3a9c1e8b2d74a6f91c0e5d8a7b3f210 to. The prefix is a fixed, non secret label; everything after it is the actual entropy, so publishing your prefix scheme in your docs (you should) costs the entropy nothing. It costs an attacker nothing to guess the prefix, but it costs your incident responders nothing to grep for it, and it's exactly what lets GitHub's secret scanning, GitGuardian, and similar services detect a leaked key in a public repo within minutes and notify you automatically. An unprefixed random string is indistinguishable from a UUID or a session token, so nobody can build that detection against it.

Hashing. Here is the mistake that matters most in this whole Part: storing the usable key itself in your database. If your api keys table has a column holding the actual key string, then anyone with read access to that table, a compromised credential, a leaked backup, a curious contractor, an injection bug, can use every key in it immediately. You've turned "read access to one table" into "full API access to every customer at once." The fix mirrors password storage: store a one way hash, never the key. When a request arrives with sk live abc123., you hash the presented value and compare to the stored hash; a match authenticates the request. Nobody, not you, not an attacker who steals your whole database, can reconstruct the original key from a hash. The real consequence: you can only show the full key to the customer once, at creation time, because you never stored it. Every key dashboard you've ever used that shows for existing keys is displaying a separately stored plaintext fragment, the last 4 or so characters, kept purely for human recognition, alongside the hash used for actual verification. One important detail people get backwards: password hashing algorithms like bcrypt or argon2 are deliberately slow, to defend against brute forcing low entropy human chosen passwords. A 256 bit random key has enough entropy that brute forcing the hash is already infeasible regardless of speed, so a fast cryptographic hash like SHA 256 is the correct choice for keys, using a slow hash here just adds needless latency to every single API call, since you hash the presented key on every request to compare it.

Live vs. test. A developer integrating with your API needs to write code, run it, watch it fail, fix it, run it again, often dozens of times, before trusting it anywhere near real data. If the only available key touches production, every one of those iterations risks a real email, a real charge, a real record some human downstream has to notice and clean up. Live/test key pairs give every account two parallel universes: a test key hitting a sandboxed environment (Part 9 covers what a good sandbox looks like), a live key hitting the real one, with identical endpoints, identical shapes, identical error codes, so the code a developer writes against test keys is the exact code that runs against live keys, no separate "test SDK" to learn. This separation doubles as a safety valve for you: if a key ever gets logged accidentally or pasted into a support ticket, the blast radius depends entirely on whether it's live or test, which is exactly why the prefix has to make that distinction unmissable at a glance, not buried in an internal database column.

Giving programs revocable access. A key isn't a one time password, it's a standing grant, which means it needs a lifecycle: visibility into what it's been doing, and the ability to kill it instantly without touching anything else. Concretely, every key needs a customer chosen label (so "the key our billing script uses" isn't a mystery six months later), a creation date, a last used at timestamp, and a revoke action that takes effect immediately, not on the next deploy, not after a cache expires. A customer who suspects a leak needs to be able to kill the key in the time it takes to click a button. That immediacy is a real engineering commitment: if your servers check keys against a cache that refreshes every ten minutes, "immediately" secretly means "within ten minutes," and that gap is exactly the window an attacker with a stolen key needs. Decide your actual revocation latency deliberately, measure it, and tell customers the real number instead of letting them assume zero seconds.

Worked example.

Issuing a key: generate at least 256 bits of entropy from a cryptographically secure random number generator (never a seeded or predictable source). Prepend the fixed prefix sk live or sk test depending on environment. Run the full string through SHA 256 before it ever touches disk. Store the hash, a last 4 display fragment, a customer label, timestamps, and a revoked at column (nullable, null means active), never the raw key. Return the full key in the creation API response exactly once; no later read of that resource, dashboard or API, can ever reproduce it. On every incoming request, hash the presented key, look up the hash, check that, and update last used at. Revocation is a single row update, flip revoked at to now, and it must be picked up by the very next request, not eventually. A customer emailing support asking you to "just resend" a lost key gets a new key issued and the old one revoked, you cannot literally resend it, because you never stored anything that could be resent.

Check yourself.
Why is a fast hash (SHA 256) the correct choice for API keys, when a slow hash (bcrypt/argon2) is the correct choice for human passwords?
What real security property does a key prefix like sk live provide, beyond being cosmetically informative?
Why does a platform need multiple, individually labeled, individually revocable keys per account instead of one shared key per account?

(Self check: (1) passwords are low entropy, humans pick memorable ones, so slow hashing defends against brute force guessing; API keys are high entropy random strings from a CSPRNG, so brute forcing the hash is already infeasible regardless of hash speed, and since you hash on every single request, a slow hash adds pure latency with zero security upside. (2) it lets automated secret scanning tools reliably detect your exact key format when it leaks into a public repo or log, triggering fast automatic notification, and it lets a human glance at a raw string and instantly know whether it's high stakes (live) or low stakes (test). (3) a single shared key ties every integration point together, rotating or revoking it breaks the billing cron job, the mobile app, and the internal dashboard all at once, and a leak from any one of them forces revoking all of them; separate labeled keys let you kill one integration without touching the others, and last used timestamps let you tell which keys are actually load bearing.)

Part 4, Secret Rotation.

Handle: "Assume every key leaks; the only question is whether you can swap it without downtime."

The mechanism.

Part 3 gave you a key that can be issued and revoked. This Part is about what happens after issuance, across the credential's entire lifetime. The mental shift: stop designing for "a key might leak" and start designing for "a key will leak, on a timeline you don't control, and you'll usually be the last to know." Keys leak in boring, unglamorous ways, committed to a public repo, pasted into a Slack channel, logged in plaintext by a customer's own crash reporter, sitting in a Postman collection someone exports and emails around, echoed into a CI build log. None of this requires a clever attacker. It requires an integrator to be a normal, busy engineer who copy pastes a value once and then forgets it exists.

The old world instinct is "we'll rotate keys when we suspect a leak." That's reactive, and reactive means slow, someone has to notice, decide, coordinate, and act, usually under pressure, usually after damage is already done. The platform mindset instinct is: rotation is a routine operation, not an incident response. If rotating a key is as easy and safe as deploying a config change, people will do it proactively, on a schedule, before a contractor's access should lapse, before an employee who had the key leaves the company. If rotating a key is scary and can break production, nobody does it until it's forced on them, which is exactly when it's most costly.

Three mechanisms do the real work here, and conflating them is the single most common mistake:

Rotation introduces a new credential and retires an old one without a gap where nothing works and without a moment where both credentials must be swapped atomically. The key design constraint is overlap: the old key and the new key must both be valid for some window, so the integrator can update every system that holds the old value, servers, CI, background workers, mobile configs pushed via remote config, before the old one actually dies. Skip the overlap and you're not offering rotation, you're offering "regenerate and hope they update everything before it breaks at 2am."

Revocation is different in kind, not just degree: it's an immediate, one way kill of a specific credential, triggered by suspected or confirmed compromise, not by a schedule. Revocation needs to be fast, seconds, not "next deploy", and needs to invalidate the credential everywhere it's checked, which means your key validation path can't be cached indefinitely somewhere that won't see the revocation. A revoke that takes 20 minutes to propagate because of a stale cache is a broken feature wearing a working feature's clothes.

Expiry is revocation's proactive, passive cousin: a credential dies on its own on a known schedule whether or not anyone acts. It matters for keys meant to be short lived by design (sandbox test keys, temporary contractor access) and it matters as a backstop for keys that would otherwise never get rotated because nobody remembered, an org policy of "keys expire after 12 months unless renewed" catches the credentials that would otherwise live forever inside some forgotten cron job.

Underneath all three sits a detection layer: leaked credential scanning. External scanning, services like GitHub's secret scanning recognize your key's format (a stable prefix from Part 3 helps enormously) in public and private commits and can call a webhook you register, notifying you within minutes of your own customer's key showing up in a public repo. Internal scanning, your own logs, error trackers, and support ticket systems are prime leak surfaces too: a customer pastes a stack trace containing an Authorization header into a support ticket, or your backend accidentally logs full request headers. Scanning your own systems for your own key format is table stakes, not optional hardening.

Worked example.

An integrator calls your "rotate" endpoint. You issue a brand new key and mark it active while leaving the old key rather than immediately dead, nothing breaks for them at this exact moment, which is the entire point. You set a default grace period (commonly a week to 30 days depending on how core the credential is) and surface a countdown to the integrator via dashboard banner and email so it isn't a silent cliff. You email the account owner immediately on rotation, an unexpected rotation the owner didn't request is itself a security alarm, potentially a sign of account takeover, and again as the grace window closes. Separately and independently, a revoke action stays available at all times, even with no new key issued: "kill this specific key right now" has to work standalone, because sometimes the right move is "kill it and make them request fresh access," not "kill it and hand them a replacement." Meanwhile GitHub's secret scanning webhook fires because someone accidentally committed the old, already overlapping key to a public repo, your system auto revokes it immediately (it was already scheduled to expire, but you confirm and alert rather than wait) and notifies the account owner that a leaked key was found and killed.

Check yourself.
Why does a rotation flow that kills the old key the instant the new one is issued fail to deliver rotation's actual benefit, even though a new key was genuinely issued?
Name two real differences between revocation and expiry, beyond "one is manual, one is automatic."
What's wrong with measuring "revocation works" purely by checking that a database row's status flipped to revoked?

(Self check: (1) if the old key dies the instant the new one exists, the integrator gets no window to update every system holding the old credential, functionally the same risk as a hard cutover with a friendlier button. The entire value of rotation is the overlap period that lets migration happen without an outage. (2) revocation is event triggered by a specific concern and typically needs speed and immediacy; expiry is time triggered, needs no human decision at the moment it fires, and functions as a routine backstop rather than an incident response, they also usually have different UX, a deliberate confirmed dashboard action versus a silent background policy. (3) the database status only matters if every system authorizing requests actually checks current status before granting access, if auth reads from a cache or replica that isn't invalidated on revoke, the key keeps working in practice for however long that cache lives, regardless of what the database row says.)

Part 5, The OAuth App Model.

Handle: "API keys are 'this is me'; OAuth is 'this app may act as me.'"

The mechanism.

Two ways to let a guest into your house. Way one: hand them your own house key, the same one you use, no "guest" copy, no record of which door they opened or when. To revoke it, you have to change your own lock. Way two: punch a code into a keypad that opens only the front door, only between 9 and 5, and hand that to the guest. You can revoke it without touching your own key, see exactly when it was used, and the guest never learns your real combination.

API keys (Part 3) are the house key. They authenticate a program, your own backend, or a trusted server to server integration, and whoever holds the key can do anything it's scoped to do, forever, until rotated. That model breaks down the instant the actor isn't your own backend but a third party app acting on behalf of one of your individual users. A user wants to connect "BudgetApp" to their bank data. BudgetApp is not your employee, not a system you trust with unlimited access, and definitely not someone who should ever see the user's password. The user wants to grant BudgetApp a narrow, revocable, inspectable permission, read my transactions, nothing else, without BudgetApp ever holding a credential that could impersonate the user everywhere else.

That's what OAuth's authorization code flow solves. It isn't really a login mechanism, it's a delegation protocol: a way for a resource owner (your user) to grant a specific, bounded capability to a specific, registered third party, mediated by you, without any secret ever passing through the third party's hands in a form that could be replayed as "I am this user."

Four actors, four trust levels, get this taxonomy right and everything else follows:
Resource owner, your user, the person who owns the data and alone can consent to sharing it.
Client, the third party app (BudgetApp). Not trusted with the user's login credentials, and in the "public client" case (mobile app, single page app) can't even be trusted to keep a secret confidential, since anyone can decompile the app or read the JS.
Authorization server, you. You authenticate the user, show them what BudgetApp is asking for, record their consent, and mint short lived proof of that consent.
Resource server, also you (often the same service). It holds the actual data and checks incoming requests for valid proof of authorization before returning anything.

The core trick is that the flow never lets the client see anything long lived until after an identity check has happened over a channel the client's front end never touches. Walk it end to end:
App registration, ahead of time. Before any user is involved, BudgetApp's developer registers an OAuth app with you: a name, an exact redirect uri, maybe a logo. You issue a client id (public, safe to embed anywhere) and, for confidential clients, a client secret (private, lives only server side). This registration is what makes the whole system accountable, every grant traces back to a named, revocable app, never an anonymous caller.
Redirect to you, with intent. The user clicks "Connect" inside BudgetApp; BudgetApp redirects the browser to your endpoint with client id, redirect uri, the scope it wants (Part 6), and a state value for CSRF protection.
You authenticate the user and ask for consent. The user is now on your domain. BudgetApp's code never sees this login. You show a real consent screen: "BudgetApp wants to: read your transactions. It will NOT be able to: move money." User approves or denies.
You redirect back with a code, not a token. On approval, you redirect to BudgetApp's registered redirect uri with a short lived, single use authorization code, plus the echoed state. This code is deliberately useless on its own, proof "the user said yes," not a usable credential.
The client exchanges the code for tokens, server to server. BudgetApp's backend, not the browser, takes the code and calls your endpoint directly, authenticating with client id and client secret. This hop never touches the user's browser.
You return an access token (and usually a refresh token). The access token is what BudgetApp actually uses on API calls, via. It's short lived by design, minutes to a couple hours, and scoped to exactly what was approved. The refresh token is longer lived and lets BudgetApp mint new access tokens without re prompting the user, until revoked or itself expired.

Why the two step "code, then token" dance instead of just handing back a token directly at step 4? Because the redirect at step 4 travels through the user's browser, browser history, referrer headers, proxies, a nosy extension. Anything landing in a redirect URL is exposed to that entire surface. A single use code that's worthless without a client secret only the legitimate backend holds limits the blast radius of that exposure to almost nothing. A raw access token in the same spot would be directly usable by whoever intercepted it.

Worked example.

The consent screen a user actually sees:

And the server to server exchange behind it:

Notice what's deliberately absent: the user's password, an unscoped "do anything" token, a refresh token with no expiry. Every field states a limit, expires in, scope, or is scoped to exactly the grant approved.

Mobile apps and SPAs can't keep client secret confidential, so they use PKCE (Proof Key for Code Exchange) instead: the client generates a random secret, sends its hash at the step, and presents the original secret at, closing the gap left by having no real client secret to authenticate with.

Check yourself.
Why does the authorization code flow hand back a code in the browser redirect instead of the access token itself?
What's the difference in trust level between client id and client secret, and why does that matter specifically for mobile apps?
A user clicks "revoke" on BudgetApp from your Connected Apps settings. What actually has to happen server side for that to take effect?

(Self check: (1) the redirect travels through the comparatively exposed browser channel, history, referrer headers, proxies, so a single use, otherwise worthless code limits what an interceptor can do with it; the real token exchange happens server to server, authenticated with the client secret, out of the browser's reach, which is the only channel that can safely carry something directly usable. (2) client id is public and safe to embed anywhere, including client side code; client secret authenticates the app itself and must stay confidential, but mobile apps and SPAs can't actually keep anything in their binary or JS confidential, so they're "public clients" and need PKCE instead of relying on a secret they can't protect. (3) the access token(s) and refresh token(s) issued to that client for that user need to be invalidated in your token store so subsequent API calls using them are rejected by the resource server, and the refresh flow can no longer mint new access tokens for that grant.)

Part 6, Scopes & Least Privilege.

Handle: "Ask for the keys to one room, not the whole building."

The mechanism.

You handed a valet your car key, not your house key, not your office badge, not the key to a safe deposit box, your car key, and only because you're standing right there watching them park it. If the valet company got breached tomorrow and every key they'd ever collected leaked, you'd want to know: could a stranger now get into your house? If the answer is no, it's because the key you gave out only ever opened one door.

That's what a scope is. Part 5's OAuth flow gave a third party app a way to act on a user's behalf, but "act on a user's behalf" is dangerously vague until you say which behalf, for what. A scope is the sentence that finishes that thought. It's the difference between "this app can act as you" and "this app can read your calendar and nothing else, and the user watched us say so in plain English before clicking Allow."

Least privilege is the discipline behind the mechanism: default to granting the smallest set of permissions that lets the integration do its job, and make it structurally awkward for an integrator to ask for more than they need. Not because you distrust developers, because you distrust breaches, and you can't un leak a token. A compromised integration whose token only ever had is a bad afternoon. A compromised integration whose token had full account access because nobody bothered to scope it is a breach notification email to every one of your users.

Every API call carries two layers of authorization that must both say yes, and understanding this is the whole lesson:
What the user could theoretically permit, their own role, plan tier, or account permissions inside your product.
What the user actually did permit for this specific app, the scopes attached to the token, decided at consent time.

The token's authority is the intersection of those two, never the union. A user who's themselves an admin with full account access can still install an integration and grant it only, the app gets read only order access even though the user who authorized it could see everything. Scopes are a ceiling the user places on the app, not a grant of the user's own ceiling. This means your authorization check at request time isn't just "is this token valid", it's "is this token valid, AND does it carry the scope this endpoint requires, AND does the user who granted it still hold that underlying permission themselves." That third check matters more than people expect: if a user's role gets downgraded after they authorized an app, the app's token shouldn't retain access the user no longer has. Scopes are necessary but not sufficient, the user's live permissions are still the outer bound.

Where teams get this wrong is treating scopes as a checkbox on a consent screen UI rather than as the actual authorization model enforced on every single endpoint. If your API has fifty endpoints and your scope check only covers ten of them, the other forty run on ambient trust, "well, they got a valid token, so.", which is the exact unscoped blast radius problem you were trying to solve, just hidden one layer down.

Design guidance that holds up in practice: name scopes, coarse enough to be memorable, fine enough that dangerous actions get their own scope. Genuinely dangerous actions, deleting a customer, issuing a refund, changing a billing plan, deserve their own named scope even if exactly one endpoint sits behind it, because you want the consent screen to say the scary sentence out loud rather than have it ride along silently inside a general grant. Write the plain language, one sentence, user facing description of a scope before you ship it, if you can't explain in a sentence a non technical person understands in three seconds, the boundary is probably wrong. And support incremental authorization from day one: don't force an app to request every scope it might ever need at initial install. Let it request a minimal set up front and ask for more later, in context, when the user is about to use a feature that actually needs it, visibly, through a real fresh consent step, never a silent server side escalation the moment a request hits a 403 (that's a scope bypass wearing incremental authorization's name).

Worked example.

An app starts with just at install. Weeks later, the user turns on an invoicing feature inside the app, which triggers a second, visible consent screen, "Also: create and void invoices", before the app is issued a new token carrying. The user sees and approves each grant of new capability, every time. If instead the platform silently upgraded the token's scope the moment the app hit a 403 on an invoice endpoint, that's not incremental authorization, it's the app effectively deciding its own permissions, and it defeats the entire point of asking.

Check yourself.
A user with full admin access authorizes a third party app and grants it only. Can that app's token ever be used to delete a customer record?
Why is folding a dangerous action like refund issuance into an existing broad scope (say, ) worse than it sounds?
Why is it safer to launch a new API with even a coarse read/write scope split than with one single full access scope, even if you're confident you won't need finer granularity soon?

(Self check: (1) no, the token's authority is the intersection of what the user could permit and what they actually granted, never the user's own ceiling; the token only carries, so any endpoint requiring must reject it with 403 regardless of the user's underlying role. (2) the consent screen for never mentions refunds, so users approve refund issuance capability without ever seeing that sentence, a leaked token for what looks like a routine order sync integration now carries the ability to move money. (3) splitting a scope later, once integrators already depend on the coarse version, is a breaking change, you either break every existing token or leave the old broad grant permanently available for backward compatibility, which defeats the narrowing entirely. Starting with even a minimal split costs little and preserves your ability to add finer scopes later without breaking anyone.)

Part 7, Limits & Quotas.

Handle: "Every integrator is a stranger with a for loop, cap them before they cap you."

The mechanism.

Picture your public API as a single kitchen serving many restaurants, each sending in orders through the same door. If one restaurant starts sending a thousand orders a minute because their code has a retry bug, and there's no system managing the flow, every other restaurant's food comes out late or not at all. The kitchen didn't slow down for everyone on purpose, it just has no notion of "your turn is up" for any single customer. Rate limits and quotas are that notion: the mechanism by which a shared, finite resource (your servers, your database, your third party API costs) gets divided fairly among unrelated parties who don't know or trust each other and can't coordinate among themselves. You're the only party positioned to enforce fairness, because you're the only one who can see all the orders at once.

Two mechanisms usually get bundled under "limits," and conflating them causes real confusion for both API designers and integrators:

Rate limits are about velocity, how many requests in how much time. They protect infrastructure from being overwhelmed in a burst, and reset continuously on a short rolling window: rate limited at 2:00:05pm, maybe not by 2:00:10pm.

Quotas are about volume over a billing or plan period, how many requests, records, or units of some resource an account gets before the meter runs out, resetting on a long, predictable cadence (daily, monthly). Running out usually means "come back tomorrow" or "upgrade your plan," not "wait ten seconds."

Both exist because "unlimited" is a promise you can't actually keep once your API has more than one customer. Every plan tier you sell is, underneath, a limits configuration, free tier gets 100 requests/day and 1 req/sec, paid tier gets 100,000/day and 20 req/sec. The pricing page and the rate limiter are the same document viewed from different angles.

The failure mode that makes this whole Part necessary is the noisy neighbor problem. Without per app or per key isolation, one integrator's bug, traffic spike, or intentional abuse consumes capacity that other integrators paid for or were promised. A single shared budget with no partitioning is not a limits system, it's a system waiting for one bad actor to take everyone else down. The core engineering decision: limits must be scoped to the smallest unit you can attribute traffic to, per API key, or per OAuth app, never just per account, and never globally. If one account can spin up multiple keys or authorize multiple OAuth apps, account level only limits just move the noisy neighbor problem inside the account instead of solving it.

There's a second, quieter failure mode: dishonest or unhelpful 429 responses. A bare "429 Too Many Requests" with no other information forces every integrator to guess your limits by trial and error, which produces more retries, more jitter, more load, the opposite of what the limit was protecting against. An honest 429 includes, at minimum: a header telling the caller exactly when to retry; rate limit headers on every response, not just 429s, so well behaved clients can self throttle before ever being rejected (commonly, ); and a response body naming which budget was exceeded, rate or quota, because these need to feel different to the caller. A rate limit is "slow down, try again in a few seconds", transient, self correcting, no human action needed. A quota exhaustion is "you're done until next month unless you upgrade", it should point at a concrete next step, because the integrator's own retry loop cannot fix it.

For the algorithm itself: fixed window (e.g. "100 requests per calendar minute") is simplest but allows a burst at window boundaries, a client can send the full limit right before the boundary and the full limit again right after, achieving nearly double the intended rate for a two second span. Sliding window smooths that out at moderate implementation cost. Token bucket / leaky bucket allows short bursts up to a bucket size while enforcing a steady average rate, and is what most production API gateways use because it matches how real traffic actually behaves, bursty, not uniform. You generally don't need to invent this yourself; it's exactly what API gateway products and rate limiting middleware already solve.

Worked example.

A Growth tier integrator sends 500 requests in one second, well under their 250k daily quota, but far over their 300 req/min rate limit. They get a, a header, and a body saying, a transient signal, no human action needed, just back off and retry. A different integrator on the same tier trickles requests slowly across the whole day but the calendar month is nearly over and their cumulative usage crosses 250,000, they get a (or a plan specific error code) saying, with a link to upgrade. Same HTTP status, completely different meaning, and the response body is what tells them which situation they're actually in.

Check yourself.
What's the functional difference between a rate limit and a quota, and why does conflating them in your docs or error responses actually hurt integrators?
Why is limiting only at the account level insufficient once an account can create multiple API keys or authorize multiple OAuth apps?
Why should you expose remaining budget headers on successful responses, not just on 429s?

(Self check: (1) a rate limit governs velocity over a short, continuously resetting window and protects against bursts; a quota governs volume over a billing period and protects against total consumption tied to a plan. Conflating them means integrators can't tell a transient "slow down" from a hard "you're done until next month," so they build retry logic that's wrong for one of the two cases. (2) the account is no longer the smallest attributable unit, a single account with five keys or five OAuth apps can still let one misbehaving key or app starve the others, just now inside the account instead of across accounts; limits need to be scoped to the smallest identity you can actually attribute traffic to. (3) it lets well behaved clients self throttle before being rejected, turning the limit into a gauge integrators can watch rather than a wall they hit blind, this measurably reduces the number of 429s and the support tickets that follow them.)

Part 8, Webhooks Out.

Handle: "Don't make them poll for news, call them when it happens."

The mechanism.

Every mechanism so far in this course answers questions integrators ask: they send a request, you send a response. That's the inbound half of the platform. But a huge class of integrations don't want to ask questions, they want to know things as they happen. A payment succeeded. A shipment left the warehouse. A subscription was cancelled. An integrator could poll every 10 seconds forever, but that's expensive for them, expensive for you, and always a little bit late. What they actually want is for you to call them.

A webhook is an HTTP request your server makes to a URL the integrator gave you, carrying a payload describing something that just happened. It inverts the direction of the API: you go from being a server that only responds to being a client that also initiates. That inversion is why webhooks are hard, you're now making outbound HTTP calls to arbitrary third party servers you don't control, over a network that fails in every way networks fail, and you have to do it reliably enough that integrators trust it more than polling. (If your platform also has a separate companion guide on receiving webhooks from other providers, this Part is the mirror image of that, you're now the sender, doing everything that guide told integrators to expect.)

Four moving parts, and almost every production bug traces back to conflating two of them:

Events. Something happened inside your system worth telling the outside world about, payment.succeeded, subscription.cancelled. An event is a fact, timestamped and immutable. You write it to a durable event log or outbox table in the same transaction as the state change that caused it, so the event can never be lost between the state change committing and the notification being queued.

Subscriptions. An integrator's app registers a webhook endpoint URL and tells you which event types it cares about, per app or per account configuration.

Delivery attempts. For each event matching a live subscription, you make an HTTP POST to the subscriber's URL with a signed payload. This is the part that fails constantly, DNS hiccups, TLS handshakes, 500s, timeouts, integrators redeploying their server at exactly the wrong moment. Delivery attempts are logged separately from events, since one event can generate many attempts across many subscribers.

Delivery guarantee. You promise at least once, never exactly once. This single word is the load bearing design decision of the whole Part, and it's worth sitting with why. If you send a request and get no response, a timeout, a connection reset, you cannot distinguish "the receiver never got it" from "the receiver got it, processed it, and the response got lost." The only safe move is to retry. Retrying means the receiver might get the same event twice. So the honest, buildable guarantee is at least once delivery plus an idempotency key, a stable, unique event ID on every payload, and you push deduplication to the one party who can actually do it cheaply: the receiver, who checks "have I seen this event ID before?" That ID isn't decoration, it's the mechanism that makes the entire guarantee work.

Two things new builders consistently get wrong. First: delivering the webhook synchronously, inline with the triggering request. If you call directly inside your checkout handler, that integrator's downtime becomes your downtime, your checkout latency and reliability become hostage to some third party server you don't control. Always write the event, commit, return to your caller, and let a background worker handle delivery afterward, fully decoupled. Second: chasing "exactly once." It isn't achievable over a network with retries, design for at least once from day one, because retrofitting dedup semantics onto integrators who already built assuming exactly once is a genuinely painful migration for everyone.

Signing proves the request came from you and wasn't forged by anyone who guessed the webhook URL. You sign every payload with a secret unique to that subscription and send the signature as a header, an HMAC over a timestamp plus the raw request body, computed with the subscription's signing secret. Including the timestamp lets the receiver reject old, replayed requests. Signing the raw bytes rather than a re serialized version avoids the classic bug where whitespace or key ordering differences silently break signature verification for reasons that have nothing to do with security.

Retry policy balances "give them a real chance to recover" against "don't hammer a dead endpoint forever." The standard shape is bounded exponential backoff, waits that grow, e.g. 1 minute, 5 minutes, 30 minutes, 2 hours, with a max attempt count or a max total retry window (commonly 24 72 hours), after which the event is marked permanently failed and surfaced to the integrator somewhere they'll actually see it, not silently dropped. A 5xx or timeout from the subscriber means "I'm having a bad moment, try again", exactly what backoff exists for. A 4xx (other than 429) usually means "this request is permanently wrong for me", e.g. they returned 410 Gone because they deleted the endpoint, and retrying that forever wastes effort on both sides. A 429 from the subscriber means they're asking you to slow down, respect it, back off harder than your default schedule.

Fan out is the last piece: a single event might need to go to every app subscribed to that event type for that account. Delivery attempts are tracked per (event, subscription) pair, not per event, and one slow or failing subscriber must never block or delay delivery to the others, the same per integrator isolation principle from Part 7's noisy neighbor problem, applied to your outbound delivery infrastructure this time.

Worked example.

The event's journey: your order update handler updates order status and inserts an event row in one transaction, commits, and returns to the caller immediately, the caller never waits on delivery. A background worker dequeues the pending event, looks up live subscriptions for order.shipped, and POSTs the signed payload. On a within the timeout, it's marked delivered. On a timeout, 5xx, or connection error, it's marked failed and scheduled for retry with the same event ID, using bounded exponential backoff, until either a successful delivery or the retry window is exhausted, at which point it enters a terminal failed exhausted state, visible in the integrator's dashboard, with a manual redelivery button so a bug on their end doesn't require a support ticket to recover from.

Check yourself.
Why is "exactly once" delivery not achievable over a network with retries, and what do you build instead?
Why must webhook delivery be decoupled from the request that triggered the underlying event?
Why shouldn't integrators rely on webhooks arriving in the same order the underlying events occurred?

(Self check: (1) you can't distinguish "the receiver never got the request" from "the receiver got it and processed it, but the response was lost", both look identical, a timeout, to the sender. Retrying is the only safe response to that ambiguity, which means duplicates are possible; you build at least once delivery with a stable event ID and let the receiver deduplicate using that ID. (2) delivering inline makes your API's latency and reliability hostage to a third party server you don't control, write the event durably in the same transaction as the state change, return to the caller immediately, and let a background worker handle delivery and retries. (3) retries can cause a later event to be delivered successfully before an earlier event still working through its retry schedule, so delivery order isn't event order unless you explicitly design and promise an ordering guarantee, most platforms don't. Integrators should use a timestamp or sequence field in the payload, not arrival order.)

Part 9, Developer Experience.

Handle: "The API is the engine; docs, SDKs, and a sandbox are the whole car."

The mechanism.

By this point in the course you've built a well designed public contract, keys and rotation that keep it safe, OAuth for third party apps, scopes that keep access narrow, quotas that keep it fair, and webhooks that push events out instead of forcing integrators to poll. The API itself is done. Almost nobody will succeed with it anyway, not because the API is bad, but because the API is not the product. The product is the experience of going from "I want to integrate with this" to "my code just did the thing" without ever needing to ask you a question. That experience is developer experience, or DX, and it lives entirely in the layer around the API: the docs someone reads first, the sandbox they test against, the SDK that hides your HTTP quirks, the quickstart that gets them a working call in minutes, and the changelog that tells them what changed before it silently breaks their integration.

The number that best predicts whether someone finishes integrating or bounces to a competitor is time to first call (TTFC): the minutes between "I found your docs" and "I got a real, successful response from your API." Everything in this Part exists to shrink TTFC without you personally being in the loop for each individual developer, because you cannot pair program with every integrator. The docs, sandbox, SDKs, and quickstart have to do the explaining for you, at 2am, to someone whose first language may not be yours, who has never talked to anyone on your team, and who is going to make assumptions about how your API works based on partial reading. Your job is to make the correct assumption also the easy one.

Five pieces work together as a single system:

The sandbox, a separate, consequence free environment. Test API keys from Part 3 point here. Critically, a sandbox that starts empty is nearly useless: a developer's first move is, and if it returns, they've learned nothing about your data shapes, pagination, or edge cases. A seeded sandbox, pre populated with realistic sample data covering the interesting cases (a customer with no orders, one with a failed payment, one with a cancelled subscription), lets someone explore your API's real shape before writing a line of code that creates anything.

SDKs (client libraries), thin, language specific wrappers that turn "construct a request, set headers, serialize JSON, handle retries, parse errors" into a native function call. Not a different API, the same API with the friction sanded off. Handled well, an SDK also encodes your best practices (retrying 429s with backoff from Part 7, verifying webhook signatures from Part 8, refreshing OAuth tokens from Part 5) so integrators get those for free instead of getting them wrong.

Reference docs, the exhaustive, structural description of every endpoint, parameter, field, error code. Not where people start, where they go when they already know roughly what they want and need the precise contract. Best generated from an OpenAPI/Swagger spec so they can never silently drift from reality; docs that lie are worse than no docs, because they cost the integrator the time of trusting them first.

The quickstart, a single, short, opinionated path: "do exactly these five things in this order and you'll have a working integration." Not comprehensive, aimed squarely at the first five minutes. Its job is to produce one early win, because a developer who has made one real successful call will push through friction later; one still failing on step one after twenty minutes will leave.

The changelog, the dated record of what changed and whether it's breaking. This is what lets an integrator trust you enough to build against you at all, because it's how they find out about a change before it silently breaks their production system. It's the connective tissue to Part 10: a versioning policy is a promise, and the changelog is where you keep it visible.

These five aren't independent features you build once, they're a system where each part reduces the burden the others carry. A great quickstart plus a seeded sandbox means the reference docs only need to be correct, not persuasive. A great SDK means the reference docs' HTTP level detail matters less because most people never touch it directly. Skimp on any one piece and the burden shifts onto the others, and eventually onto your support inbox.

Worked example.

A team runs a DX audit and finds: their sandbox exists but starts empty (high TTFC impact, first call teaches nothing); there's no quickstart, just reference docs (high impact, no single path to first success); reference docs are hand written and four months stale (medium impact, drift risk); no SDKs exist (medium impact, raises the floor for every integrator); changelog is ad hoc Slack announcements (medium impact, trust/breakage risk); and TTFC itself isn't even measured, which blocks knowing whether any of the above fixes actually help. They fix in priority order: seed the sandbox with five representative records including one error case, first, before writing a single new doc page. Then write and time a single goal quickstart cold, on a machine with none of their own tooling, stopwatch running; if it takes more than about 10 minutes or requires skipping a step because "that part's obvious," it's not done. Then generate reference docs from their OpenAPI spec instead of hand maintaining a separate page. Then ship a hand tuned SDK for their top two integrator languages, determined from actual sales/support conversations, not a guess, rather than an auto generated stub in twelve languages nobody uses. Every support ticket that asks "how do I." or "why did this fail." gets routed back as a DX bug report: three people asking the same question isn't three tickets, it's one missing sentence in the quickstart or one missing sample data case in the sandbox.

Check yourself.
Why does an empty sandbox fail at its actual job, even though it's technically safe and consequence free?
What's the difference in purpose between a quickstart and reference docs, why do you need both instead of just a very good reference doc?
Why is time to first call a better thing to optimize for than "docs completeness"?

(Self check: (1) a sandbox's job isn't just safety, it's teaching the shape of the API, realistic responses, pagination, edge cases like errors and empty states. An empty sandbox is safe but teaches nothing, so the developer ends up doing that discovery in production instead, exactly the risk the sandbox was supposed to remove. (2) a quickstart gets a stranger to one real success fast by picking a single opinionated path and hiding everything else; reference docs describe every option exhaustively for someone who already knows roughly what they're doing. A perfect reference doc still fails a brand new developer because it presents everything at once with no path through it, a different job than the quickstart does. (3) docs completeness is easy to inflate, more pages, more words, without actually helping anyone get started, and it doesn't tell you whether developers are succeeding. TTFC is an outcome metric that directly measures whether the thing you actually care about, developers succeeding quickly, is happening, and it's measurable, so you can tell whether a given DX investment actually helped.)

Part 10, Versioning & the Long Game.

Handle: "Every endpoint you ship is a promise you can't take back, plan how you'll break it."

The mechanism.

Every other Part in this course taught you how to build a good door into your system: a clean contract, credentials, scopes, limits, webhooks, docs. This Part is about what happens after strangers walk through that door and start living in the house. Internal code has one property that makes change easy: you can find every caller, grep the monorepo, see every call site, fix them, ship. A public API destroys that property on purpose, which was the whole point of Part 1's "one way door": letting strangers integrate without asking permission. That means you can never again see every caller. Some integrator wired your API into a script four years ago; the person who wrote it left the company; it still runs every night at 3am, pulling data your business depends on them trusting.

Versioning and deprecation are the discipline of changing a system you can't fully see the users of, without breaking the ones you can't see. It's not a technical problem first, it's a governance problem. The technical mechanisms, a version header, a sunset date, a changelog entry, are cheap. The hard part is deciding, as an organization, what you owe the people who built on you, and holding that line for years after the engineer who made the promise has moved to a different team. This Part is aimed at the platform owner deciding policy, what counts as breaking, how long a deprecated version stays alive, who gets told and how, how much of the org's future roadmap gets mortgaged to old commitments, not at an individual integrator interacting with one mechanism.

A version is a compatibility promise, not a release label. Internally, "version 2.3.1 of the billing service" might just mean "whatever's currently deployed." Externally, "API v2" means "this shape, these fields, these semantics, until we tell you otherwise, with enough notice to migrate." The number is a contract boundary.

Breaking vs. non breaking is a strict definitional line, not a judgment call, or every engineer draws it differently and integrators get bitten by "safe" changes that weren't. Non breaking, roughly: adding an optional response field, adding a new endpoint, adding an optional request parameter with a sensible default, loosening a validation rule. Breaking: removing or renaming a field, changing a field's type or meaning, changing a field from optional to required, changing default behavior, tightening validation, changing error/status codes for existing conditions, changing pagination behavior or sort order, anything an integrator could be silently depending on. That last category is where teams get burned: sort order that was never contractually promised but has held stable for two years is, in practice, part of the contract per Hyrum's Law from Part 1. What you document is what you promise; what integrators observe is what they build against. Undocumented does not mean safe to change.

Three versioning mechanisms, and you don't need a fourth: URI versioning, highly visible, cache friendly, trivial to see what you're pinned to, but implies whole resource tree versions bump together, encouraging big bang jumps. Header versioning, keeps URIs stable, allows finer grained versioning, but is invisible in a browser bar and easy for an integrator to forget, so the unset default becomes a silent trap. Media type versioning, most "correct" from a REST purist standpoint, least used in practice because it's unfamiliar and painful to test with a browser or curl. Date based versioning deserves special mention: it lets you ship a breaking change to new integrators immediately while existing ones stay pinned to the version they first integrated against, without you ever formally "cutting v3", each account defaults to the version live on their signup date, and can opt into a newer date via header. This trades a single global deprecation clock for a rolling one; you still eventually retire old dates, just with more in flight at once.

Deprecation is a lifecycle, not an announcement. "We're deprecating v1" is a wish, not a plan. The real stages, each with an exit criterion: Current (actively developed) becomes Deprecated (successor ships, sunset date announced, still fully functional) becomes Sunset warning (sunset date approaches, automated and direct outreach to active callers) becomes Retired (requests rejected, pointed at the new version and a migration guide). The stage most often skipped is Sunset Warning, actively finding the accounts still calling the deprecated version from your own access logs and telling them specifically, not just posting a changelog entry nobody proactively reads. A changelog post is necessary but not sufficient; a targeted email to the 40 accounts still sending requests, sent to the account owner, is what actually moves migration.

The backward compatibility commitment is a business decision disguised as an engineering one. There's no universally correct support window length, it trades integrator trust (long windows = safe to build on us) against engineering cost (every supported version is code paths, test suites, on call surface maintained forever). What matters is that the commitment is written down and honored, not that it's any particular length. A short, reliably honored window builds more trust than a long window you blow through under pressure. The worst position: publishing "12 months" and quietly extending v1 because one large customer complained, now every integrator on every version has learned your dates are theater, and future deprecations get ignored until you actually break them.

Never ship a breaking change silently, even to fix a bug. If existing behavior was wrong but integrators rely on it, fixing it is breaking from their point of view, and goes through the same version bump process as any other breaking change, no matter how much you want to just patch it in place because "it was always a bug."

The highest leverage engineering investment in this entire lesson: when a breaking change is needed, design a compatibility shim, a translation layer that serves old version requests using new version logic, instead of maintaining full parallel implementations. It turns "N supported versions" from "N codebases, each showing up in every incident's scope" into "one current implementation plus N thin adapters." Ship the new version alongside the old one, never a hard cutover; both must be live and correct simultaneously for the entire deprecation window. Retire only after confirming zero traffic for a safety window past the sunset date.

Worked example.

An API's published policy: URI versioning, whole API granularity. Current version v2; v1 is deprecated, sunset 2027 01 15. Breaking changes get a minimum of 6 months' notice; deprecated versions get a minimum 12 month support window, measured from the day active callers of the affected version are emailed, not from the changelog post date. When v3 design work starts, engineering first designs the compatibility shim that lets v1 and v2 requests both be served by v3's internal logic, rather than standing up three parallel codebases. On the deprecation date for v1, the team's access logs already answer "which accounts are still on v1", that query was built before the policy doc was written, not after. Those accounts get a direct email at announcement, again at 6 weeks before sunset, and again at 1 week before sunset. On sunset day, v1 requests get rejected with a clear error pointing at the v3 migration guide (not a bare 404), and the shim is removed only after the team confirms zero v1 traffic for a safety window.

Check yourself.
Why is Hyrum's Law a stronger argument for what you must treat as a compatibility promise than your own API documentation is?
A teammate wants to skip the sunset warning outreach step because "we already posted it in the changelog three months ago." What's wrong with relying on that alone?
Your team ships a bug fix that changes a response field from always present to sometimes null. Is that breaking under this Part's definitions? Does it matter that the change fixed a real bug?

(Self check: (1) documentation states intent; Hyrum's Law says usage creates obligation regardless of intent. With enough integrators, any stable observable behavior, documented or not, becomes something someone's code depends on, so the real contract is "everything integrators can currently observe," not "everything we wrote down." (2) a changelog is read reactively, when something already broke, not proactively months before a deadline. Without direct outreach to accounts still showing traffic on the deprecated version, you have no signal on who's actually at risk and no lever to move stragglers before the sunset date arrives. (3) yes, it's breaking, whether the old behavior was a bug is irrelevant to whether integrators built against it; if code depended on the field always being present, this change can crash or corrupt their integration. It ships as a new version with notice, not a silent patch, regardless of the underlying motivation being a legitimate fix.)

Closing the loop: how the ten Parts fit together.

Part 1 established that publishing is irreversible and your customers are invisible, everything after it is a technique for managing that fact without going insane. Part 2 turned that mindset into an actual surface: nouns, opaque IDs, cursors, a hard line between contract fields and internal fields. Parts 3 and 4 gave that surface a credential a machine can hold, issued, hashed, prefixed, and built to survive the leak that will eventually happen. Parts 5 and 6 gave it a second, more careful credential for when the caller is a third party app acting on a specific human's behalf, narrowed to exactly the room that human agreed to open. Part 7 protected the shared resource itself from any one integrator, honest or not. Part 8 flipped the direction, so integrators stop having to ask you for news and start getting told. Part 9 wrapped the whole thing in the product that actually gets it adopted, because a correct API nobody can figure out how to use might as well not exist. And Part 10 is the closing argument: every one of those nine decisions is a promise, version, and policy question you'll be answering for as long as the API stays public, which, per Part 1, is functionally forever, once the first stranger integrates.


Part 5. Platform Mindset.

Platform Mindset.
A public API turns strangers' code into your customer base, and every endpoint you ship is a promise you can't quietly take back.

Tier: 1/10 Platform Mindset Lesson handle:

Intuition.

When you build a feature for your own product, you know every caller. If you rename a field, you grep the codebase, fix the call sites, ship. If something breaks, you get a Slack message from a teammate before lunch.

A public API breaks that loop. The moment you publish api.yourproduct.com, the callers are no longer people you employ or can see. They're a payroll system a customer's contractor wired up eighteen months ago and then left the company. They're a Zapier integration a solo founder built on a weekend and now depends on for their whole business. They're a script some enterprise IT team scheduled in cron and forgot exists. None of them are in your Slack. None of them filed a support ticket saying "hey, I'm calling every night at 2am." You find out they exist only when you change something and their system quietly starts failing, often days or weeks later, when someone finally notices the reports stopped generating.

This is the core shift of this whole guide: everything internal is reversible with effort. Everything public is a contract. The rest of this ladder, keys, OAuth, scopes, rate limits, webhooks, versioning, are all just techniques for managing the fact that you've made a promise to people you'll never meet and can't call back.

What's actually happening.

Two properties make a public API categorically different from an internal one, and both compound with time.

Invisible customers. Your internal consumers are a known, enumerable set, other services, other teams, code you can grep for. Your API's consumers are an open set. You don't know how many there are, what they built, how deeply integrated they are, or whether the person who wrote the integration still works there. A field you consider "obviously deprecated and unused" might be load bearing for a single customer's finance pipeline, and you will not know that until it breaks and they escalate, possibly publicly, on Twitter/X or Hacker News, where a broken integration reads as "this company doesn't respect its API."

One way doors. Internally, a bad decision costs you a refactor. Publicly, a bad decision costs you forever, or costs you a deprecation project measured in quarters. Every field you add, every endpoint you expose, every behavior you don't explicitly reserve the right to change becomes something someone, somewhere, will depend on, including behaviors you never intended to guarantee. This is sometimes called Hyrum's Law: with enough consumers of an API, it does not matter what you promised in the contract; all observable behavior of your system will eventually be depended on by somebody. Return an array in a particular order "by coincidence of implementation," and within a year some integrator's code silently assumes that order is guaranteed. You didn't promise it. They depend on it anyway. You break it, they break, and from their side it looks exactly like you broke a promise, because functionally, you did.

The two properties feed each other. Because you can't see your customers, you can't warn them individually before a change. Because every change is a one way door, you can't safely guess who's affected and skip warning them. The only way out is to treat the API surface itself, not just your internal implementation, as the product, and to design and change it with the discipline you'd apply to a legal document, not a code file.

Takeaway: internal callers are a known set you can coordinate with; public callers are an unknown set you can only design carefully for in advance.

This reframes the job. Designing a public API isn't "expose the internal model over HTTP." It's product design for a customer segment that can't give you real time feedback, can't be interviewed before you ship, and communicates almost exclusively through silence (it works) or breakage (it doesn't). Your job is to make correct usage easy and incorrect assumptions hard to accidentally form, because you won't be there to correct them.
Common misconception: "It's just an internal API that we also expose externally, so I can treat it the same way." Once external code depends on it, the cost of change goes from "recompile and redeploy" to "coordinate a deprecation across an unknown, unreachable population, over a timeline measured in months." Same looking endpoint, completely different cost structure the instant a stranger's code calls it. The internal/external line isn't about who can call it, it's about who you can reach when you need to change it.

The workflow (copy this).

A practical checklist for approaching any new public facing surface with a platform mindset, before you write the first route handler:
Ask "who can't I see?", Before designing an endpoint, assume it will be called by someone you will never talk to, running code you will never read, for a use case you didn't anticipate. Design defensively for that unknown caller, not just for your own frontend's current needs.
Write the contract before the implementation. Decide what you're promising (response shape, status codes, field meanings, error semantics) separately from how you built it. If you can't write it down in plain language, you're not ready to publish it. (Rung 2, The Public Contract, covers this in depth.)
Never expose anything "temporarily." There is no such thing as a temporary public field. If it's reachable, someone will build on it, and "temporary" becomes "load bearing" the moment the first integrator ships. If it's not ready to be a permanent promise, don't expose it, put it behind an internal only flag or a clearly marked unstable/beta namespace with its own explicit disclaimer.
Default to hiding, not showing. Every field, endpoint, and behavior you expose is something you now maintain forever or must formally deprecate. Start minimal. It is trivial to add a field later; it is a multi quarter project to safely remove one.
Assume silence means it's still in use. No support tickets, no complaints, no visible traffic drop off you trust, none of that means an endpoint is safe to change. Low or zero traffic in the metrics you can see does not mean zero real users; it can mean your metrics are wrong, or the one integrator who uses it calls it rarely but critically (e.g., a monthly billing reconciliation job).
Put a version and a policy on it from day one. Decide, before your first external caller, how you will communicate breaking changes and how long you will support old versions. Retrofitting a versioning policy after you have live integrators is far more painful than starting with one. (Rung 10 covers the full lifecycle; the point here is that the decision to have a policy happens now, at rung 1.)
Write down what "supported" means. Distinguish, explicitly, stable/documented/supported behavior from incidental implementation detail. Anything not explicitly documented as guaranteed should be treated internally as "may change", and ideally your docs say so outright, so integrators know not to depend on it.

Produce the artifact.

Before writing any code for a public API, produce a one page Platform Commitment Memo. This isn't the technical contract (that's rung 2), it's the higher level decision record that a product or engineering lead should sign off on before the first external developer gets a key. It should answer, in plain prose:
Why are we becoming a platform? (e.g., "let customers automate their own workflows," "let partners embed our data," "reduce support load from manual CSV exports"). If you can't state the reason, you can't later decide what's in scope to expose and what isn't.
Who is the audience? Internal customers building automations for themselves? Third party ISVs building products on top of you? Enterprise IT teams? This shapes almost every later decision (auth model, docs depth, support tier).
What are we willing to support for how long? A rough, honest answer, even "we commit to a minimum of 12 months' notice before removing any documented field" is enough to start. This becomes the seed of the versioning policy in rung 10.
What is explicitly out of scope for v1? Name the things you will deliberately not expose yet (e.g., write access, bulk export, webhooks) so the surface area stays small and intentional rather than "everything the internal API happens to have."
Who owns the pager for this? A public API that breaks at 2am for a customer in another timezone needs an owner. Naming them now, before launch, avoids the scramble later.

Keep this memo to about half a page. Its value isn't length, it's forcing the "this is a product with its own customers" conversation to happen deliberately, before the URL is live, rather than being discovered by the team six months in when the first breaking change incident happens.

Pitfalls.
Treating "nobody's supposed to use this" as protection. If a URL is reachable and returns useful data, someone will eventually find and depend on it, through your own docs, through a support engineer sharing it informally, or through simple discovery (browser dev tools, API explorers, curious integrators poking at your domain). "Unsupported" is not the same as "unused."
Shipping fast internally, then flipping a flag to make it public. An endpoint built for your own frontend's convenience often bakes in assumptions (auth context, error handling, field meanings) that are fine for code you control and dangerous for code you don't. Making something public isn't a permissions toggle, it's a design review.
Assuming low usage means low risk. The integrator with the fewest calls per day can be the one with the highest blast radius, a nightly reconciliation job, a compliance export, a billing sync. Call volume is not a proxy for importance.
Confusing "we can technically still see the field" with "we're still allowed to change it." Once it's public, the question is never "do we still need this internally," it's "has any external caller come to depend on it", and you usually can't fully answer that.
Waiting for complaints as your deprecation signal. By the time integrators complain, they're often already broken in production. A platform mindset means proactively communicating changes (changelogs, deprecation headers, advance notice) rather than treating silence as consent and complaints as your only feedback channel.
Believing a beta or "v0" label lowers the stakes. In practice, labeling something "beta" changes almost nothing about integrator behavior, people build on beta APIs constantly, especially if there's no stable alternative yet. The label reduces your legal/political cover, not the actual number of people who will be upset when it changes.

Terms used.
Public API, An API surface reachable by parties outside your own engineering organization, including customers, partners, and third party developers, as opposed to a service to service API used only internally.
Invisible customer, A consumer of your API you cannot enumerate, contact, or observe directly; you only learn about their existence and needs indirectly, through traffic patterns or breakage.
One way door, A decision that is expensive or practically impossible to reverse once made; contrasted with a "two way door," a decision you can cheaply undo. Publishing an API surface is treated as a one way door because removing or changing it after external adoption carries real cost and risk.
Hyrum's Law, The observation that with a sufficient number of consumers of an API, all observable behavior of the system, whether documented as a guarantee or not, will eventually be depended upon by someone, making even "undocumented implementation detail" effectively part of the contract in practice.
Deprecation, The formal process of announcing that a public API element will be removed or changed, giving integrators advance notice and a migration path, rather than removing it without warning. (Covered in depth in rung 10.)
Platform, A product designed to be built upon by others, where the primary value delivered to at least some customers is the ability to integrate, automate, or extend, rather than direct end user use of your own interface.

Going deeper.
Look up "Hyrum's Law" (the general form of the observation described above) for further reading on why undocumented behavior becomes a de facto contract at scale, useful vocabulary for internal conversations about why a "small" change is riskier than it looks.
Read the public API documentation and changelog of any large developer platform you already use (payment processors, cloud providers, and CRM vendors are common examples) and specifically look for their deprecation policy or "API versioning" page. Compare the tone and specificity of their commitments to your own team's current (possibly nonexistent) policy, this is a fast way to calibrate what "taking this seriously" looks like at a mature company.
Rung 2 (The Public Contract) picks up directly from here: once you've accepted that publishing is a one way door, the natural next question is exactly what surface, resources, identifiers, pagination, you commit to and what you keep hidden.
Rung 10 (Versioning & the Long Game) is the other bookend: it turns the informal commitments in this lesson's memo into a formal, governed policy with a real deprecation lifecycle.

Check yourself.
Why is "nobody complained, so it's probably not being used" an unreliable signal for whether it's safe to change or remove a public API field?
What does it mean to say publishing an API is a "one way door," and how is that different from shipping an internal only feature that turns out to be wrong?
Explain Hyrum's Law in your own words, using an example that isn't in this lesson.
Your team wants to expose a debug info field on API responses "just for a couple weeks while we investigate an issue." Using the ideas in this lesson, what's wrong with that plan, and what would you do instead?
What's the difference between "documented as stable" and "technically observable" in a public API response, and why does that distinction matter?

Answers
Low or zero visible traffic isn't proof of low usage, your metrics might not capture the caller, or the caller might use the field rarely but critically (e.g., a monthly billing job). Silence in your dashboards is not the same as silence from every real integrator; you cannot see the ones who haven't complained yet because they haven't been affected yet, not because they don't exist.
A one way door means the decision is expensive or practically impossible to reverse, once external, unreachable parties build on a public surface, removing or changing it risks breaking their systems and requires a formal, often months long deprecation process. An internal only feature that's wrong can usually just be fixed or rolled back quickly because you control (or can reach) every caller.
Hyrum's Law: with enough users of an API, every observable behavior, even ones you never explicitly promised, will end up being depended on by someone. Example (any reasonable one counts): if an API happens to always return results in insertion order without documenting that guarantee, eventually some integrator's code will assume that order and break silently when you optimize the query and the order changes.
The problem is that "temporary" and "public" don't mix, once debug info is reachable, someone can start depending on it within days, and removing it later requires the same deprecation discipline as any other public field, regardless of your original intent. Instead: keep the debug information out of the public response entirely, log it server side, put it behind an internal only auth scope, or gate it behind a clearly labeled unstable namespace with an explicit "not supported, may disappear without notice" disclaimer if it truly must be externally visible.
"Documented as stable" is what you've explicitly promised to maintain and give notice before changing. "Technically observable" is everything a caller can actually see or infer from a response, whether or not you intended to promise it. The distinction matters because, per Hyrum's Law, integrators will eventually depend on observable but undocumented behavior too, so the practical scope of your contract is often larger than the scope you think you've committed to.

TL;DR.
A public API has customers you can't enumerate, can't contact, and can't observe directly, design for the caller you'll never meet.
Publishing an API surface is a one way door: cheap to add, expensive or impossible to cleanly remove once strangers depend on it.
Hyrum's Law: given enough consumers, all observable behavior, documented or not, becomes something someone depends on.
Low visible usage is not evidence of low risk; the quietest integrator can have the highest blast radius.
There is no such thing as a "temporary" public field, anything reachable will get built on.
Default to hiding, not exposing; it's trivial to add a field later, brutal to safely remove one.
Decide your versioning and deprecation notice policy before your first external caller, not after.
Write a short Platform Commitment Memo (why, audience, support commitment, out of scope, owner) before writing the first public route.
"Beta" and "unsupported" labels reduce your cover, not the number of people who will actually build on it.
Treat silence from integrators as "still depending on it," not as consent to change.


Part 6. Designing The Public Contract.

The Public Contract.
Designing an API surface strangers can use without asking you questions, resources, identifiers, pagination, and what to hide.

Tier: 2/10 The Public Contract Lesson handle:

Intuition.

Think about the difference between a conversation and a contract. A conversation tolerates ambiguity, you can say "the recent ones" and the other person asks "recent as in today, or this week?" A contract can't do that. It has to spell out exactly what "recent" means, in writing, in advance, because nobody's going to be in the room when it's read.

Your internal endpoints are conversations. You and the frontend team share a Slack channel. When something's unclear, someone asks, someone answers, the code changes by Thursday. Your public API is a contract. The people reading it are integrators you'll never meet, writing code you'll never review, deploying it to production on a timeline you don't control. If the contract is ambiguous, they will each resolve the ambiguity differently, and you will find out about it eighteen months later when you try to change something and three of them break in three different ways.

This lesson is about the actual clauses of that contract: how you name things (resources), how you let people point at things (identifiers), how you hand back more things than fit in one response (pagination), and, just as important, what you refuse to put in the contract at all (what to hide). Get the shape right here and every later rung, auth, scopes, limits, versioning, has something solid to hang off of. Get it wrong and you're versioning your way out of a hole for years.

What's actually happening.

A public API surface is a promise about shape, not just behavior. When a stranger reads your docs and writes code against, they are not just calling a function, they are encoding assumptions into their own codebase: that invoices have IDs, that IDs look a certain way, that fetching one returns a certain set of fields, that a list of invoices arrives in a certain envelope, that fields they don't recognize are safe to ignore. Every one of those assumptions is something you either deliberately designed or accidentally implied. Strangers can't ask you which one it was.

Three design choices carry almost all of that weight.

Resources over actions. Internal APIs often grow around procedures. That's fine when the caller is your own frontend, which was written by someone who can read the backend source or walk over and ask. It's not fine for a stranger, because a verb shaped API has no consistent grammar, every endpoint is its own dialect, and the integrator has to learn each one from scratch. A resource shaped API, nouns, not verbs, with a small fixed set of things you do to any noun (list, fetch, create, update, delete), means an integrator who has read one endpoint's docs already has a strong guess about how every other endpoint behaves. That guessability is the entire point. It's what lets someone build against your API from the docs alone, without a support ticket.

Identifiers as promises. An ID is the one piece of data a caller is guaranteed to store somewhere outside your system, in their database, their logs, their support tickets, sometimes hard coded in a script that runs unattended for years. That means an ID format is one of the most durable commitments you will ever make. If you hand out sequential integers, you've told the world three things you probably didn't mean to: roughly how many orders you have, that order 4820 exists and can probably be enumerated, and that IDs are guessable well enough to be worth trying. Opaque, prefixed, random identifiers (ord 9f8c2a.) leak none of that, and the prefix is free documentation, anyone staring at a raw ID in a log file instantly knows what kind of object it names. The other identifier promise is permanence: once an ID is issued, it must keep resolving to the same object forever, or to a clear "gone" response, because you cannot reach into a stranger's codebase and change what they persisted.

Pagination as the shape of "many." Every "list" endpoint eventually returns more than fits in one response, and how you communicate "there's more" is a contract decision, not an implementation detail. Offset based pagination  is intuitive but silently corrupts under concurrent writes, insert a row while someone's paging through and they'll either see an item twice or miss one, and they'll never know it happened. Cursor based pagination  is stable under mutation because the cursor points at a specific item's position rather than a numeric offset, at the cost of being less convenient for "jump to page 7." For a public API where you don't control the client and can't guarantee they'll notice silent data corruption, cursors are almost always the right default.

Underneath all three of these sits the same discipline: decide what's part of the contract and what's an implementation detail, and make the line visible in the response itself. Fields you return are contract. Fields you don't return are free to change. The trap is the middle ground, internal fields that leak into responses "just because the object had them", because once a field is visible, some integrator, somewhere, will start depending on it, whether you documented it or not. This is sometimes called Hyrum's Law: with enough users of an API, every observable behavior of your system will be depended on by somebody, regardless of what your contract promises. Hiding a field is cheap. Un hiding a field you shipped by accident is not.

Every field you expose is a decision between "free to change" and "promised forever", there is no unmarked middle ground.
Common misconception: "We'll just document which fields are internal and integrators will know not to rely on them." They won't. If a field is present in the JSON response, some fraction of integrators will read it, build logic on it, and never look at the docs again. The only reliable way to keep a field non contractual is to not send it.

The workflow (copy this).

A repeatable sequence for designing (or auditing) any resource before it goes public.
Name the resource as a noun, plural, lowercase, stable., not or. If you're tempted to add a verb to the path, you probably have a sub resource or an action that belongs as a POST to a nested collection, not a new top level verb endpoint.
Pick the identifier format before you pick the database key. Decide: opaque and random, or does this resource genuinely need to be human typeable (rare)? Add a type prefix (inv, cus, sub ). Never expose your database's auto increment primary key directly, generate or wrap it.
Draw the line between contract fields and internal fields for this resource, explicitly, in writing, before the first response goes out. Two columns: "returned and promised" vs. "not returned." Nothing lives in a third, undocumented column.
Decide the list shape once, for every collection endpoint, not per endpoint. Pick cursor based pagination as your house style. Every list response gets the same envelope: an array of items plus a cursor for "more," regardless of which resource it's listing. Consistency here is what lets an integrator write one pagination helper and reuse it against your whole API.
Decide your error shape once, for every endpoint. A stranger's error handling code should not need to branch on which resource failed. One consistent error envelope (a machine readable code, a human readable message, ideally a field pointing at what was wrong) applied everywhere.
Write the one example that a stranger will actually copy paste, a full request and full response, with real looking (not "foo"/"bar") field values, before you consider the resource done. If you can't write a clean example, the shape isn't finished.
Ask "what happens when this list is empty, when this ID doesn't exist, when this field is null?" for every resource. These edge cases are exactly what strangers hit first, because they're integrating against a sandbox with almost no data in it (more on sandboxes in a later lesson).

Produce the artifact.

Design one resource end to end using the workflow above. Use a resource from your own product if you have one in mind; otherwise use invoices as a stand in, the shape transfers directly.

1. Resource and identifier decision

2. Contract fields vs. internal fields

3. Single canonical example (this is what goes in the docs verbatim)

4. List endpoint with cursor pagination

5. Error envelope, used identically everywhere

If you did this exercise for real, you now have a decision record you can point future you (or a teammate) at instead of re litigating "wait, why do we prefix IDs like that?" six months from now.

A consistent contract lets integrators generalize from one endpoint to the whole API without ever contacting you.

Pitfalls.
Leaking your database schema through your response shape. If your public JSON has the same field names, nesting, and nullability quirks as your internal ORM models, you've made your database schema part of your public contract. Now every internal migration is a potential breaking change.
Sequential or otherwise guessable IDs. Beyond the enumeration/privacy risk, sequential IDs invite integrators to do arithmetic on them ("the next one is probably N+1"), which is exactly the kind of undocumented behavior that becomes load bearing and then breaks.
Offset pagination on a frequently mutated collection. It looks done in a demo with static seed data and then silently drops or duplicates rows in production the moment two operations interleave, and because it's silent, nobody notices until a customer complains their totals are wrong.
Returning fields "because the object already has them." The cheapest way to accidentally make a promise you didn't mean to make. Every field is a design decision, not a side effect of serialization.
Inconsistent pagination or error shapes across endpoints. If paginates with cursors and paginates with page numbers, or if one endpoint's errors are (a string) and another's are (an object), integrators can't write one client, they have to special case your own API against itself.
Designing the happy path only. The empty list, the missing ID, the null optional field, these are not edge cases for someone building a sandbox integration with a handful of test records. For them, that's the main path.
No versioning story before the first breaking mistake. You don't need to design the full versioning policy yet (that's rung 10), but every resource decision here should assume that if you got it wrong, the fix is a new version, not a silent change, so get it as right as you reasonably can now.

Terms used.
Resource, a noun shaped thing your API exposes (an invoice, a customer), addressed by a stable path and identifier, as opposed to a verb shaped remote procedure call.
Identifier (ID), the string a caller uses to refer to a specific resource; in a public API, ideally opaque, type prefixed, and permanent.
Pagination, the mechanism for returning a subset of a large collection along with a way to fetch the rest.
Cursor based pagination, pagination where "the next page" is defined relative to a specific item (a cursor), not a numeric offset, making it stable under concurrent inserts/deletes.
Offset based pagination, pagination using a numeric page number or skip count; simple but unstable if the underlying collection changes between requests.
Envelope, the consistent outer wrapper around a response (e.g., ) that stays the same shape across every endpoint of a given kind.
Contract field, a field in a response that you are committing to keep returning, with a stable meaning, as part of the public API.
Hyrum's Law, the observation that with enough users of an API, every observable behavior (documented or not) will eventually be depended on by someone.
Breaking change, any change to a public contract that could cause correctly written existing integrations to fail or misbehave.

Going deeper.
This lesson deliberately stays inside "what does one resource look like." The next rungs build the credential and authorization layer on top of this surface: L03, API Keys issuing keys that call the resources you just designed, and L06, Scopes and Least Privilege restricting what each caller can see or touch on them.
The consistency principle here, one envelope shape, one error shape, applied everywhere, is what makes rung 9's SDKs and generated docs possible at all; a generator can't produce a clean SDK from an inconsistent surface.
Rung 10, versioning, is the long term consequence of every decision in this lesson: a field you exposed carelessly here is a field you'll be stuck maintaining, or breaking, under whatever versioning policy you eventually adopt.

Check yourself.
Why is a sequential integer ID a worse choice than an opaque, prefixed ID for a public API, even if your internal database uses sequential integers as primary keys?
What specifically goes wrong with offset based pagination when the underlying collection is being written to concurrently, and why is cursor based pagination immune to it?
A teammate says "let's just return the whole database row, it's easier, we'll tell people in the docs which fields to ignore." What's wrong with that plan?
What's the difference between an "internal field" and a "contract field," and where should that line be decided, before or after the first response ships?
Why does resource shaped design (nouns + a small fixed verb set) make an API more guessable than an equivalent set of action shaped endpoints?

Answers
Sequential IDs leak information you didn't intend to share (roughly how many records exist, that neighboring IDs probably exist) and invite guessing/enumeration. They also couple your public contract to your internal storage strategy, if you ever change your primary key scheme internally, an exposed sequential ID makes that change visible and painful. An opaque, prefixed, randomly generated ID decouples the two and leaks nothing.
Offset pagination identifies "page 3" as "skip N, take M" by position. If a row is inserted or deleted before the current position while a client is paging through, every subsequent page shifts, causing the client to skip an item or see one twice, silently, with no error. Cursor pagination anchors "the next page" to a specific item's identity rather than a numeric position, so insertions/deletions elsewhere in the collection don't shift what the cursor points at.
Every field that appears in a response becomes something some integrator will build on, whether or not the docs say to ignore it (Hyrum's Law). "Ignore this field" is not an enforceable contract, the only reliable way to keep a field non public is to not return it. It also silently couples your public API to your internal schema, so any internal refactor risks becoming a breaking change.
An internal field is something used by your own system that should never appear in a public response, because you want the freedom to change or remove it without notice. A contract field is something you're explicitly promising to keep returning with a stable meaning. The line must be decided before the first response ships, once a field is out in a live response, treating it as "not really contract" doesn't stop integrators from relying on it.
With a small, consistent set of nouns and a fixed set of verbs (list/fetch/create/update/delete) applied uniformly, an integrator who has read the docs for one resource can correctly predict the shape and behavior of every other resource without reading further docs or asking questions. Action shaped endpoints have no shared grammar, each one is a one off that has to be learned individually.

TL;DR.
A public API is a contract with strangers you'll never talk to, ambiguity that a teammate would just ask about becomes a support ticket, or a silent breakage, for an integrator.
Design resources as nouns with a small fixed set of verbs (list/fetch/create/update/delete), not one off action endpoints, consistency is what makes an API guessable from a single example.
Use opaque, type prefixed, permanent identifiers. Never expose sequential database keys directly, they leak volume and invite guessing.
Default to cursor based pagination for public list endpoints; offset pagination silently corrupts under concurrent writes.
Every field in a response is a decision: contract (promised forever) or excluded (free to change). There is no safe undocumented middle ground, once shipped, a field will be relied on regardless of what the docs say (Hyrum's Law).
Apply one consistent envelope shape and one consistent error shape across every endpoint, so integrators can write one client instead of special casing your API against itself.
Design and document the empty list, missing ID, and null field cases explicitly, for a sandbox integrator, those are the main path, not an edge case.
Treat every exposed field, ID format, and response shape as a decision you'll eventually have to version around (rung 10), get it as right as possible before it ships, because un hiding is much harder than hiding.


Part 7. Api Keys.

API Keys.
The simplest credential a platform can issue, and the one most likely to end up in a public GitHub repo by accident.

Tier: 3/10 API Keys Lesson handle:

Intuition.

An API key is a password with no username attached to it, handed to a program instead of a person. That single sentence explains almost every design decision in this lesson.

Because there's no username, the key itself has to carry identity, which is why you prefix and structure it. Because it's handed to a program, it usually lives in a config file, an environment variable, or a CI secret store, all of which leak more often than a human's memory does, which is why you never store it in a form you could hand back to an attacker. Because programs run in different environments, a developer's laptop, a staging server, production, you need a way to say "this key is allowed to touch fake data" versus "this key can charge real cards," which is why live and test keys exist as a first class distinction, not a naming convention someone made up.

Everything else, hashing, prefixing, revocation, is just the engineering consequence of taking those three facts seriously.

What's actually happening.

An API key is a bearer credential: whoever presents it gets whatever access it grants, no additional proof of identity required. That's the entire trust model, and it's worth sitting with how thin it is. A password usually rides alongside a username and often a second factor. An OAuth token rides inside a signed envelope with an expiry and a specific set of scopes negotiated through a flow. An API key, on the other hand, is typically just a long random string, sent in a header on every request, and if someone else has the string, they are your integrator as far as your server is concerned.

That thinness is a feature, not an oversight, it's what makes API keys so useful. There's no handshake, no redirect flow, no token refresh dance. A developer pastes a string into a config file and starts making requests. This lesson sits at tier 3 for a reason: it's the credential you reach for before you've built anything more sophisticated, and for machine to machine integrations where there's no "user" to authenticate on behalf of, it often remains the right choice permanently. (Lesson 5 covers what happens when a third party app needs to act on behalf of your users, that's a different problem, solved with OAuth, not API keys.)

Given that thinness, three design moves absorb almost all of the risk: prefixing, hashing, and separating live from test.

Prefixing: making keys self identifying.

A raw random string like f3a9c1e8b2d74a6f91c0e5d8a7b3f210 tells you nothing by looking at it. Is it a test key or a live key? Which service issued it? Should a secret scanning tool flag it if it shows up in a commit?

Compare that to or sk test 51H8x. Now the string is self describing:
sk (or whatever prefix you pick) identifies which product or key type issued it, so a security tool scanning a giant monorepo full of different vendors' secrets can tell at a glance what it found.
live vs test tells a human, and more importantly, an automated scanner, the blast radius of exposure. A test key leaking is an annoyance. A live key leaking is an incident.
The prefix is a fixed, non secret string. Everything after it is the actual entropy. This means you can publish your prefix scheme in your docs (you should) without weakening the key at all, the prefix costs an attacker nothing to guess, but it costs your incident responders nothing to search for either.

This is also why prefixes matter for your own tooling. GitHub's secret scanning, GitGuardian, and similar services partner with API providers specifically because a distinctive, documented prefix lets them detect a leaked key in a public repo within minutes and notify you automatically. An unprefixed random string is indistinguishable from a UUID or a session token, so nobody can build that detection.

Hashing: storing what you can verify, not what you can use.

Here is the mistake that matters most in this whole lesson: storing the key itself in your database.

If your api keys table has a column that contains the actual usable key string, then anyone with read access to that table, a compromised database credential, a leaked backup, a curious contractor, an injection bug, can use every key in it immediately. You've built a single point of failure that turns "read access to one table" into "full API access to every customer."

The fix is the same one you'd apply to passwords: store a one way hash of the key, not the key. When a request comes in with sk live abc123., you hash the presented value and compare it to the stored hash. If they match, the request is authenticated. Nobody, not you, not an attacker who steals your database, can reconstruct the original key from the hash.

This has a real, sometimes annoying consequence: you can only show the full key to the customer once, at creation time. After that, your own dashboard cannot display it back, because you never stored it. This is why every API key dashboard you've ever used shows something like for existing keys, a stored last 4 or so plaintext fragment (kept separately, purely for human recognition) alongside the hash used for actual verification. The full value existed for one moment, in one API response, and the customer was told, usually in bold red text, to copy it now because it won't be shown again.

A secondary consequence: password hashing algorithms like bcrypt or argon2 are deliberately slow, because passwords are low entropy and need protection against brute forcing. API keys are typically 128+ bits of real randomness, brute forcing the hash is infeasible regardless of speed, so a fast cryptographic hash (SHA 256) is the normal choice for API keys, not a slow password hash. Using a slow hash here just adds needless latency to every single API request, since you're hashing the presented key on every call to compare it. This is a detail worth getting right early, because retrofitting a hashing scheme onto live traffic later is painful.

Live vs test: separating consequence from experimentation.

A developer integrating with your API needs to write code, run it, watch it fail, fix it, and run it again, often dozens of times, before they trust it near real data. If the only key available touches production, every one of those iterations risks sending a real email, charging a real card, or creating a real record that a human downstream has to notice and clean up.

Live/test key pairs solve this by giving every account two parallel universes: a test key that talks to a sandboxed version of your API (see lesson 9 for what a good sandbox environment looks like) and a live key that talks to the real one. Same endpoints, same request/response shapes, same error codes, the code the developer writes against test keys is the same code that runs against live keys, so there's no separate "test SDK" to learn. The only difference is which side of the wall the requests land on.

This separation is also a safety valve for you as the platform. If a key ever gets logged accidentally, printed in an error message, or pasted into a support ticket, the blast radius depends entirely on whether it's a live or test key, which is exactly why the prefix has to make that distinction unmissable at a glance, not just in your internal database schema.

Giving programs revocable access.

The last piece: a key isn't a one time password, it's a standing grant. That means you need a lifecycle around it, the ability to see what a key has been doing, and the ability to kill it instantly without touching anything else.

Concretely, this means every key needs, at minimum: a name or label the customer chose (so "the key our billing script uses" isn't a mystery six months later), a creation date, a last used timestamp, and a revoke action that takes effect immediately, not on the next deploy, not after a cache expires. A customer who suspects a key leaked needs to be able to kill it in the time it takes to click a button, not file a support ticket and wait.

That immediacy is a real engineering commitment. If your API servers check keys against a cache that refreshes every ten minutes, "immediately" actually means "within ten minutes," and that gap is exactly the window an attacker needs. This is a good moment to decide, deliberately, what your revocation latency actually is, and to tell customers that number rather than let them assume "immediately" means zero seconds.

The workflow (copy this).

The concrete sequence for issuing and verifying a key, and the decisions embedded in each step:

The full key exists in plaintext for exactly one response, after that, your system only ever sees hashes, and revocation is a single row update that takes effect on the very next request.

Step by step, in prose:
Generate. Use your language's cryptographically secure random number generator (never or anything seeded predictably) to produce at least 256 bits of entropy.
Prefix. Prepend a fixed, documented string that encodes product and environment, sk live, sk test, or similar. Decide this scheme once, early, because changing it later means old keys and new keys look inconsistent forever.
Hash. Run the entire key (prefix included, or not, pick one and be consistent) through SHA 256 before it ever touches disk.
Store metadata, not the key. The database row holds the hash, a truncated display fragment (last 4 characters, stored in plaintext purely for the customer to recognize which key is which), a customer assigned label, timestamps, and a revoked flag.
Show once. The creation API response includes the full key. No subsequent read of that resource, dashboard, API, support tooling, should ever be able to produce it again.
Verify on every request. Hash the incoming key and look up the hash. This must be fast (SHA 256 is fast) and must check the revoked flag, not just existence.
Revoke on demand. Flipping the revoked flag (or deleting the row) must be picked up by the very next request, not eventually.

Produce the artifact.

Design the api keys table and the issuance/verification logic for a small platform. You don't need to write full production code, a schema plus pseudocode for the two hot paths (issue, verify) is the artifact.

Required fields to include and justify in one line each:
id
account id (whose key is this)
key hash
key last4 (or however much of a fragment you choose to keep, and why)
prefix or environment (live/test)
label
created at
last used at
revoked at (nullable, null means active)

Then write the two functions in pseudocode, generate, prefix, hash, store, return the full string once., hash the input, look up, check, update last used at, return the account or reject.

Check your own work against the pitfalls below before considering the artifact done.

Pitfalls.
Storing the raw key "just for support purposes." The moment there's a plaintext or reversibly encrypted key in your database, that table is as sensitive as your customers' actual credentials, and every person with database access can impersonate every customer. There is no support workflow that justifies this, issue a new key instead.
Using a slow password hash (bcrypt/argon2) for high entropy keys. These algorithms are designed to slow down brute forcing of low entropy human passwords. A 256 bit random key doesn't need that protection, and adding artificial latency to every API call for no security benefit is a real cost at scale. Use a fast hash like SHA 256.
No prefix, or an undocumented one. Without a distinctive, published prefix, secret scanning tools (GitHub's, GitGuardian's, your own) cannot reliably detect your keys when they leak into a public repo. This turns an automatic, fast incident response into a manual, slow one, if it happens at all.
Treating "test mode" as a boolean flag on a live key instead of a separate key. If the same key string can be toggled between live and test behavior by an account level setting, then a key that leaks is only as safe as that setting, and a bug that flips the setting silently sends test traffic into production or vice versa. The environment should be baked into the key itself.
Revocation that isn't actually immediate. If verification reads from a cache, replica, or CDN edge that lags the write, "revoked" can mean "revoked in 30 seconds" or "revoked in 10 minutes." That gap is a real security property you're implicitly promising, so measure it and be honest about it.
No last used at. Without it, a customer (or you) cannot tell which of their 40 keys are actually load bearing versus abandoned, which makes cleanup and incident response both harder, you can't safely revoke what you can't identify as inactive.
One key per account instead of many labeled keys. A single shared key means every integration point, the billing cron job, the mobile app, the internal dashboard, dies together when it's rotated, and a leak from any one of them means revoking all of them. Support multiple named keys per account from day one; retrofitting this is a breaking change for every existing customer.
Common misconception: "Hashing the key means we can't tell customers what their key is if they lose it." That's correct, and it's the point, not a bug to work around. The right response to a lost key is issuing a new one and revoking the old, exactly like a lost password. If you find yourself designing a way to recover the original key value, you've accidentally reintroduced plaintext storage through the back door.

Terms used.
Bearer credential, any credential that grants access to whoever presents it, with no additional proof of identity. API keys, and most access tokens, work this way.
Prefix, a fixed, non secret string prepended to a key that encodes metadata (product, environment) so the key is self describing at a glance, both to humans and to automated scanners.
Hash (one way), a deterministic function that turns input into a fixed size output from which the original input cannot be recovered. Used to verify a presented key without ever storing the usable value.
CSPRNG, cryptographically secure pseudo random number generator; the only acceptable source of entropy for generating secrets. Standard library "random" functions are usually not this by default.
Live key / test key, a pair of credentials scoped to production data and a sandboxed environment respectively, letting integrators develop and test without risk to real data.
Revocation, invalidating a specific credential going forward, without affecting any other credential issued to the same account.
Last 4 display fragment, a small, non sensitive slice of the original key stored in plaintext purely so a human can visually distinguish one key from another in a list, never used for authentication.

Going deeper.
Read how a platform you already use documents its key format and rotation guidance, most public API docs have a "Keys" or "Authentication" page that states their prefix scheme and revocation semantics explicitly. Comparing two or three is more useful than reading any one in isolation.
Lesson 4, Secret Rotation, builds directly on this lesson: it assumes keys can be issued and revoked individually (which is why multiple labeled keys per account matters) and adds the harder problem of rotating a key with zero downtime, expiry policies, and leaked credential scanning as an ongoing process rather than a one time incident response.
Lesson 5, The OAuth App Model, is the credential you reach for once "a program acts as itself" (API keys) isn't enough and you need "a third party app acts on behalf of one of your users" instead, a genuinely different trust model, not just a fancier key.

Check yourself.

Questions
Why is a fast hash (like SHA 256) the right choice for API keys, when a slow hash (like bcrypt) is the right choice for passwords?
A customer emails support asking you to "just resend" their API key because they lost it. What should actually happen, and why can't you literally resend it?
What real security property does a key prefix like sk live provide, beyond being cosmetically nice?
Why does a platform need multiple, individually labeled and revocable keys per account instead of one key per account?
Your API checks key validity against a read replica that lags the primary database by up to 15 seconds. What does "revocation" actually mean in your system, and is that a problem?

Answers
Passwords are low entropy (humans pick memorable ones), so slow hashing defends against brute force guessing. API keys are high entropy random strings (128+ bits) generated by a CSPRNG, brute forcing the hash is already infeasible, so a slow hash adds only latency with no meaningful security benefit, and keys are hashed on every single request so that latency compounds.
You issue a new key and revoke the old one, you cannot resend it because you only ever stored a one way hash of it, never the original value. This is a deliberate consequence of correct storage, not a support tooling gap.
It lets automated secret scanning tools (GitHub's, GitGuardian's, etc.) reliably detect your specific key format when it leaks into a public repo or log, and notify you or the customer fast. It also lets a human glancing at a string immediately know whether it's a live key (high stakes) or test key (low stakes).
Because a single shared key ties every integration together: rotating or revoking it breaks everything at once, and a leak from any one integration point compromises all of them. Separate labeled keys let you revoke or rotate one integration without touching the others, and let you (or the customer) see which keys are actually in use via last used timestamps.
It means revocation is not immediate, it takes effect within roughly 15 seconds, not instantly. Whether that's "a problem" depends on whether you've told customers that's the guarantee; the actual failure mode is promising instant revocation while the implementation delivers a 15 second window, since that gap is exactly what an attacker with a leaked key would exploit.

TL;DR.
An API key is a bearer credential: whoever holds the string gets the access, with no separate identity check.
Prefix every key (e.g. sk live, sk test ) so it's self describing to humans and detectable by automated secret scanners.
Never store the usable key. Store a fast hash (SHA 256, not bcrypt/argon2, keys are high entropy, unlike passwords) plus a small plaintext display fragment for recognition.
Show the full key exactly once, at creation. If your dashboard can display an existing key in full, something is architecturally wrong.
Issue separate live and test keys so integrators can develop against real request/response shapes without touching real data.
Support multiple labeled keys per account, each independently revocable, so one leaked or retired integration doesn't force rotating everything.
Track last used at so customers (and you) can tell which keys are load bearing versus abandoned.
Revocation must be effectively immediate, measure your actual propagation latency and be honest about it rather than assuming "instant."
This lesson is the floor: lesson 4 (Secret Rotation) makes leaks survivable, lesson 5 (OAuth) is what you need once a third party must act on behalf of a specific user rather than as itself.


Part 8. Secret Rotation.

Secret Rotation.
Assume every key leaks eventually, design rotation, revocation, and expiry so a leak is an inconvenience, not an incident.

Tier: 4/10 Secret Rotation Lesson handle:

Intuition.

You already learned to issue API keys as revocable, hashable credentials (Lesson 3). Rotation is what happens after issuance, over the key's entire lifetime. The mental shift is this: don't design for "a key might leak." Design for "a key will leak, on a timeline you don't control, and you'll usually be the last to know."

Keys leak in boring, unglamorous ways: committed to a public repo, pasted into a Slack channel, logged in plaintext by a customer's own crash reporter, left in a Postman collection someone exports and emails around, sitting in a CI variable that gets echoed into build logs. None of this requires an attacker to be clever. It requires an integrator to be a normal, busy engineer who copy pastes a value once and forgets it exists.

The old world instinct is "we'll rotate keys when we suspect a leak." That's reactive, and reactive means slow, someone has to notice, decide, coordinate, and act, usually under pressure, usually after damage is already done. The platform mindset instinct is: rotation is a routine operation, not an incident response. If rotating a key is as easy and safe as deploying a config change, people will do it proactively, on a schedule, before a contractor's access should have ended, before an employee who had the key leaves. If rotating a key is scary and can break production, nobody does it until it's forced on them, which is exactly when it's most costly.

The other habit to build here: leaked credential scanning isn't optional hardening, it's a floor level expectation now. GitHub scans public (and, for paying orgs, private) repos for recognizable secret patterns and will notify you or the vendor automatically. If your key format doesn't participate in that ecosystem, you're relying entirely on your customers noticing their own mistakes.

What's actually happening.

Three mechanisms do the real work, and they're distinct even though people often lump them together.

Rotation is the process of introducing a new credential and retiring an old one without a gap where nothing works and without a moment where both credentials must be swapped atomically. The key design constraint is overlap: the old key and the new key must both be valid for some window, so the integrator can update every system that holds the old value, servers, CI, background workers, mobile app configs pushed via remote config, before the old one dies. If you don't support overlap, you're not offering rotation, you're offering "regenerate and hope they update everything before their integration breaks at 2am."

Revocation is different: it's an immediate, one way kill of a specific credential, used when you know or suspect it's compromised, not on a schedule. Revocation needs to be fast (seconds, not "next deploy") and needs to invalidate the credential everywhere it's checked, which means your key validation path can't be cached indefinitely somewhere that won't see the revocation. A revocation that takes 20 minutes to propagate because of a stale cache is a broken feature dressed up as a working one.

Expiry is revocation's proactive cousin: a credential dies on its own on a known schedule, whether or not anyone asked. Expiry matters for keys that are meant to be short lived by design (sandbox test keys, temporary contractor access, session scoped tokens) and it matters as a backstop for keys that never get rotated because nobody remembered to. An org policy of "keys expire after 12 months unless renewed" catches the credentials that would otherwise live forever in some forgotten cron job.

Leaked credential scanning is the detection layer underneath all three. Two forms matter:
External scanning: services like GitHub's secret scanning recognize your key's format (a stable prefix helps enormously here, see Lesson 3) in public and private commits, and can call a partner webhook you register so you get notified the moment your own customers' keys show up in a public repo, often within minutes.
Internal scanning: your own logs, error trackers, and support ticket systems are prime leak surfaces, a customer pastes a stack trace with an Authorization header into a support ticket, or your own backend accidentally logs request headers. Scanning your own systems for your own key format is table stakes.

The two axes below are what most platforms get wrong when they first ship key management: they build issuance and forget that rotation, revocation, and expiry are three separate flows with three separate triggers, not one "regenerate key" button.

A key's life has three ways to end, scheduled retirement, immediate kill, or automatic timeout, and only rotation gives the integrator a safe window to migrate.

The workflow (copy this).

This is the sequence a platform team walks through when adding rotation to a key system that currently only supports "issue" and "delete."
Support two simultaneously valid keys per app/account, not one. Your data model needs a key to have a status (active, revoked, expired) and your auth middleware needs to accept any credential in an "active" state, not just "the current one." This is the single schema change that makes everything else possible.
Add a rotation endpoint/action that issues a new key without invalidating the old one. Calling "rotate" returns a brand new key and sets both old and new to active. Nothing breaks for the integrator at this moment, that's the point.
Set (or let the caller choose, within bounds) a grace period. A default overlap window, commonly somewhere in the range of a week to 30 days depending on how core the credential is, after which the old key auto expires. Surface the countdown to the integrator (dashboard banner, email, webhook event) so it isn't a silent cliff.
Notify on every rotation and every approaching expiry. Email or webhook the account owner immediately when a new key is issued (so an unexpected rotation, a sign of account takeover, is itself an alarm) and again as the grace window closes.
Build revocation as a separate, always available action, decoupled from rotation. "Revoke this specific key right now" must work even if no new key has been issued yet, sometimes the right move is "kill it and let them request access again," not "kill it and hand them a replacement."
Make revocation propagate fast. If key validation is cached, cap the cache TTL tightly (seconds, not minutes) or invalidate the cache entry on revoke. A revoke that "works" 10 minutes later isn't a security control.
Set a default expiry policy and enforce it uniformly, not just for keys someone happens to remember to rotate. Sandbox/test keys can expire faster than live keys. Consider forcing rotation (not just warning) past some max age for high privilege keys.
Register for leaked credential scanning on any platform your key format is likely to land in (GitHub secret scanning is the big one for developer facing products) and build the receiving webhook: on notification, auto revoke or at minimum auto flag and notify the account owner within minutes, not after a manual review queue.
Log and expose rotation/revocation history to the integrator. "Which key was used for this request, when was it created, when was it revoked, by whom/what" needs to be answerable both by your support team and, ideally, by the integrator themselves in their dashboard, this is what makes a leak investigable instead of just detected.

Rotation gives a safe migration window; revocation and leak scanning are the fast, unplanned exits that run independently of it.
Common misconception: "Rotating a key" means the old one stops working immediately, like changing a password. If that's how your rotation works, integrators will avoid rotating until they're forced to, because rotation itself becomes an outage risk. The whole value of rotation as a routine practice comes from the overlap window, old and new both valid, which is precisely what distinguishes it from revocation.
Common misconception: Expiry and revocation are the same thing with different names. They're not, expiry is time based and passive (nobody has to act, it just happens), revocation is event based and active (someone or something decided right now this credential is dead). A system that only has "delete key" has revocation but not expiry, and will accumulate forgotten, never rotated, effectively permanent keys.

Produce the artifact.

Write a one page Key Lifecycle Policy for your API, aimed at both your own team and integrators reading your docs. Include:
States and transitions, list every state a key can be in (active, overlapping, revoked, expired) and what triggers each transition. A simple table is fine; you can adapt the state diagram above.
Default grace period for rotation, and whether it's configurable per plan/tier.
Default expiry policy, do keys expire automatically at all? After how long? Does it differ for test/sandbox vs. live keys?
Revocation SLA, how fast does a revoked key actually stop working, end to end (including any caching layer)? State it honestly; if you don't know, that's the first thing to go measure.
Notification triggers, the exact list of events that generate an email/webhook to the account owner (new key issued, grace period ending, key revoked, leaked credential match found).
Leaked credential scanning coverage, which external scanners you're registered with (if any), and what your internal logging/support ticket scrubbing does about your own key format appearing in plaintext.

This artifact becomes both an internal engineering reference and, trimmed of internal detail, a section of your public API docs (tie in to Lesson 9, Developer Experience). Integrators with any security maturity will look for exactly this page before they trust you with credentials.

Pitfalls.
No overlap window ("hard cutover" rotation). Forces integrators to either risk a synchronized break or avoid rotating altogether. This is the single most common mistake and it undermines the entire premise that rotation should be routine.
Revocation that isn't actually fast. A revoke button that "works" but is masked by a 15 minute cache TTL on your auth layer gives false confidence. Test the actual end to end propagation time, don't assume it.
No expiry at all. Without a backstop, some fraction of issued keys will simply never be rotated by anyone, ever, and will sit as permanent, unmonitored attack surface for the life of the product.
Treating "regenerate" as rotation. A button that immediately invalidates the old key and hands back a new one is revocation plus issuance wearing a rotation costume. It has none of rotation's safety properties.
Silent rotation/revocation. If the account owner isn't notified when a key is created, rotated, or revoked, an attacker who compromises the dashboard itself (not just a leaked key) can rotate keys under your integrator's nose and you've lost your best early warning signal.
No stable, greppable key format. If keys don't have a recognizable, consistent prefix and shape (Lesson 3), leaked credential scanners, yours or third party, can't reliably find them, and your entire detection layer is weaker for it.
Ignoring your own systems as a leak vector. Teams build elaborate external scanning and forget that their own logs, error trackers, and support tools routinely capture full request headers, including the customer's own key.
One grace period for every credential regardless of privilege. A read only, low scope key and a full access live key don't need the same rotation cadence or expiry policy; treating them identically means either annoying low risk integrators or under protecting high risk ones.

Terms used.
Rotation, replacing a credential with a new one while keeping the old one valid for a defined overlap/grace period, so nothing breaks mid migration.
Grace period / overlap window, the span of time during which both the old and new credential are simultaneously valid.
Revocation, immediate, deliberate invalidation of a specific credential, independent of any rotation in progress.
Expiry, automatic, time based invalidation of a credential that requires no human action to trigger.
Leaked credential scanning, automated detection (by you or a third party such as a source hosting platform) of your credential format appearing somewhere it shouldn't, e.g. a public code repository.
Propagation time, how long it actually takes, end to end including any caching, for a revocation or expiry to take effect across all systems that check the credential.

Going deeper.
If your platform issues OAuth access/refresh tokens (Lesson 5) rather than long lived API keys, the same three mechanisms apply but the vocabulary shifts: "rotation" becomes refresh token exchange, and short lived access tokens make revocation propagation delay much less consequential because the token dies on its own within minutes anyway.
Look at how major API platforms structure their own key prefix and secret scanning partner programs, the pattern of "stable, recognizable prefix + registered partner webhook with a scanning platform" is close to an industry norm for anything developer facing, and reading a real vendor's public secret scanning partner docs is worth the half hour.
Secret rotation for your own infrastructure's secrets (database passwords, internal service to service credentials) is a related but distinct discipline from rotating credentials you issue to customers, the mechanisms rhyme (overlap windows, automated rotation) but the audience and blast radius differ. Don't conflate the two when writing internal policy.

Check yourself.

Questions
Why does a rotation flow that immediately kills the old key fail to deliver rotation's core benefit, even though a new key is issued?
Name two ways revocation and expiry differ, beyond just "one is manual and one is automatic."
Why does a stable, recognizable key prefix matter specifically for leaked credential scanning, as opposed to just key issuance?
What's wrong with measuring "revocation works" purely by checking that the database row's status flipped to revoked?
Give one reason a platform might want different grace periods for different key types rather than one global default.

Answers
If the old key dies the instant the new one is issued, the integrator has no window to update every system that holds the credential, it's functionally the same risk as a hard cutover, just with a friendlier UI. The benefit of rotation is specifically the overlap period that lets migration happen without an outage.
Revocation is event triggered (a specific decision made in response to a specific concern) and typically needs to be fast and immediate; expiry is time triggered, requires no human decision at the moment it happens, and is meant as a routine backstop rather than an incident response. They also usually have different UX: revocation is often a deliberate dashboard action with confirmation, expiry is a passive/background policy.
Scanners (external ones like a source hosting platform's, or your own internal log/ticket scrubbing) work by pattern matching on recognizable credential shapes. A key with no distinguishing prefix or format is indistinguishable from any other random string in a codebase or log, so nothing can reliably flag it as "this is one of our secrets" versus, say, a random UUID or hash.
The database status is only meaningful if every system that authorizes requests actually checks current status before granting access. If auth decisions are served from a cache that isn't invalidated on revoke, the key can keep working in practice for however long that cache lives, regardless of what the database says.
Higher privilege or higher blast radius keys (e.g., full access live keys) warrant shorter grace periods and stricter expiry to limit the window a leaked credential stays useful; low risk, narrowly scoped, or sandbox keys can tolerate longer windows without meaningfully increasing risk, and forcing them onto the strict schedule just adds friction for no security benefit.

TL;DR.
Design for "every key leaks eventually," not "keys might leak", that shift makes rotation routine instead of reactive.
Rotation = new + old key both valid during a grace/overlap window, so migration is safe. Without overlap, it's not really rotation.
Revocation = immediate, deliberate kill of one credential, independent of rotation, triggered by suspected/confirmed compromise.
Expiry = automatic, time based death with no human trigger, the backstop that catches keys nobody remembers to rotate.
Revocation is only real if propagation is fast end to end, including any caching layer in your auth path, measure it, don't assume it.
Notify the account owner on every rotation, approaching expiry, and revocation, an unexpected rotation is itself a security signal.
Register for leaked credential scanning (e.g. a source hosting platform's secret scanning) and scrub your own logs/support tools, your own systems are a common leak vector.
A stable, recognizable key prefix (from Lesson 3) is what makes scanning possible at all.
Vary grace periods and expiry by key privilege, high access live keys deserve tighter policy than sandbox or read only keys.
Publish a Key Lifecycle Policy: states, transitions, default grace period, expiry policy, revocation SLA, and notification triggers.


Part 9. Oauth App Model.

The OAuth App Model.
Letting a third party app act on a user's behalf, without ever handing that app your user's password.

Tier: 5/10 The OAuth App Model Lesson handle:

Intuition.

Think about the difference between two ways of letting a guest into your house. Way one: you hand them your house key, the same key you use, no copy marked "guest," no way to know later which door they opened or when. If you want them out, you have to change your own lock. Way two: you go to a keypad by the door, punch in a code that only opens the front door between 9 and 5, and hand that to the guest. You can revoke it without touching your own key. You can see it was used at 2:14pm. And the guest never learns your actual combination.

API keys (Lesson 3) are the house key. They authenticate a program, your own program, or a trusted server to server integration, and whoever holds the key can do anything the key is scoped to do, forever, until you rotate it. That model breaks down the moment the actor isn't your own backend but a third party app acting on behalf of one of your individual users. A user wants to connect "BudgetApp" to their bank data. BudgetApp is not your customer's employee, not a system you trust with unlimited access, and definitely not someone who should ever see the user's password. The user wants to grant BudgetApp a narrow, revocable, inspectable permission, read my transactions, nothing else, without BudgetApp ever holding a credential that could impersonate the user everywhere.

That's the problem OAuth's authorization code flow solves. It's not really "a login flow." It's a delegation protocol: a way for a resource owner (your user) to grant a specific, bounded capability to a specific, registered third party, mediated by you, without any secret ever passing through the third party's hands in a form that could be replayed as "I am this user."

What's actually happening.

Three actors, three trust levels. Get this taxonomy wrong and the rest of the lesson won't stick.
Resource owner, your user. The person who owns the data (transactions, contacts, whatever your API exposes) and who alone can consent to sharing it.
Client, the third party application (BudgetApp). It wants access but is not trusted with the user's actual login credentials, and in the "public client" case (mobile app, SPA) can't even be trusted to keep a secret confidential.
Authorization server, you. You authenticate the user, show them what BudgetApp is asking for, record their consent, and mint short lived proof of that consent.
Resource server, also you (often the same service, sometimes split out). It's the thing that actually holds the transactions and checks incoming requests for valid proof of authorization before returning data.

The core trick of the authorization code flow is that it never lets the client see anything long lived until after an identity check has happened over a channel the client's front end never touches. Walk it end to end:
App registration, ahead of time. Before any user is involved, BudgetApp's developer registers an "OAuth app" with you: a name, a redirect URI (the exact URL you're allowed to send users back to), and maybe a logo shown on your consent screen. You issue a client id (public, safe to embed in the app) and, for confidential clients, a client secret (private, lives only on BudgetApp's server). This registration step is what makes the whole system accountable, every access grant traces back to a named, revocable app, not an anonymous caller.
Redirect to you, with intent. When the user clicks "Connect to Your API " inside BudgetApp, BudgetApp redirects the user's browser to your endpoint, passing client id, the redirect uri it wants back, the scope it's requesting (Lesson 6), and a state value it generated for CSRF protection.
You authenticate the user and ask for consent. The user is now on your domain, logging in with your login form (or already logged in). Critically, BudgetApp's code never sees this login. You show a consent screen: "BudgetApp wants to: read your transactions. It will NOT be able to: move money." The user approves or denies.
You redirect back with a code, not a token. If approved, you redirect the browser back to BudgetApp's registered redirect uri with a short lived, single use in the query string, plus the original state so BudgetApp can verify nothing was tampered with. This code is deliberately useless on its own, it's proof "the user said yes," not a credential.
The client exchanges the code for tokens, server to server. BudgetApp's backend, not the browser, not JavaScript the user can inspect, takes that code and calls your endpoint directly, authenticating itself with its client id and client secret. This hop never touches the user's browser, so the code (already single use and short lived) can't be intercepted and replayed by anyone watching browser traffic.
You return an access token (and usually a refresh token). The access token is what BudgetApp actually uses on subsequent API calls, in an header. It's short lived by design, often minutes to a couple hours, and scoped to exactly what the user approved. The refresh token is longer lived and lets BudgetApp get a new access token without bothering the user again, until the user revokes access or the refresh token itself expires.

Why bother with this two step "code then token" dance instead of just handing back a token directly in step 4? Because the redirect in step 4 travels through the user's browser, browser history, referrer headers, proxies, ISP logs, a nosy extension. Anything that lands in a redirect URL is exposed to that whole surface. A single use code that's worthless without a client secret only the legitimate backend holds limits the blast radius of that exposure. A raw access token in the same spot would be directly usable by whoever intercepted it.

The authorization code only ever crosses the user's browser; the token exchange happens server to server, out of the browser's reach.

The workflow (copy this).

Building the "let third party apps connect" feature on your platform is an architecture decision, not a library import. Here's the sequence in the order you'll actually hit each piece:
Build an OAuth app registry first. A table of registered apps: client id, hashed client secret, allowed redirect uri(s) (exact match, no wildcards you didn't explicitly design for), allowed scopes, app name, and owner contact. This is the accountability spine everything else hangs off, no anonymous callers, ever.
Build as a user facing, authenticated page. It must (a) require the user to be logged in via your normal session, (b) validate client id and redirect uri against the registry, reject anything not an exact match, (c) render a real consent screen naming the app and the scopes in plain language, (d) on approval, generate a cryptographically random, single use, short expiry (minutes) authorization code tied to that user + client + scope + redirect uri, and (e) redirect back with code and the echoed state.
Build as a machine facing, authenticated endpoint. It must (a) require client id + client secret (or a PKCE code verifier for public clients, see Pitfalls), (b) look up the code, verify it hasn't been used or expired, verify the redirect uri matches what was used at authorize time, (c) invalidate the code immediately so it can't be replayed, and (d) issue an access token and refresh token scoped to what was actually approved.
Wire token validation into your resource server. Every API call now needs to check: is this a valid, unexpired access token, and does its scope cover the endpoint being called? This is a new authorization layer distinct from your API key checks, plan for both to coexist.
Build a token refresh endpoint. again, this time with, letting the client trade a refresh token for a new access token without re prompting the user. Decide your refresh token lifetime and rotation policy now (see Pitfalls, refresh token rotation).
Build user facing "connected apps" management. Your users need to see which third party apps have access to their account and revoke any of them, instantly invalidating the associated tokens. Without this, "least privilege" is a slogan, not a control, users have no way to walk it back.
Log every grant and revocation. You will need this for support ("why does BudgetApp say it lost access?"), for security incident response, and for the developer facing audit trail app owners expect.

Produce the artifact.

Draft the consent screen copy and the token response shape for one real scope on your platform, this is the artifact that turns "we support OAuth" into something a third party developer can actually integrate against.

Notice what the response deliberately does not include: the user's password, an unscoped "do anything" token, or a refresh token with no expiry. Every field either states a limit (expires in, scope) or is scoped to exactly the grant the user approved.

Pitfalls.
Common misconception: "OAuth is how users log into my app." No, OAuth (as covered here) is how a third party app gets delegated, scoped access to your API on a user's behalf. "Log in with Google" is a related but distinct use of the same authorization code flow, layered with OpenID Connect on top to also assert identity. If your product only needs "let users sign in," don't build this whole platform integrator machinery, that's solving a much bigger problem than the one you have.
Treating the access token like an API key. API keys (Lesson 3) are long lived and identify a program. OAuth access tokens should be short lived and identify "this app, acting for this user, with this scope." If your access tokens don't expire, you've quietly rebuilt API keys with extra steps and lost the main safety property.
Skipping PKCE for public clients. Mobile apps and single page apps can't keep a client secret confidential, anyone can decompile the app or read the JS. For these "public clients," add PKCE (Proof Key for Code Exchange): the client generates a random secret, sends its hash at the step, and presents the original secret at. This closes the gap left by not having a real client secret. If you only support "confidential client" flow with a static secret, you'll push every mobile integrator toward embedding a secret they can't actually protect.
Loose redirect uri matching. Accepting wildcard or prefix matched redirect URIs is one of the most common real world OAuth implementation mistakes, it lets an attacker register a similar looking redirect and harvest codes. Match exactly against what was registered.
Authorization codes that are reusable or long lived. A code should die the instant it's used, and expire in minutes if it's never used. A reusable code is a replayable credential wearing a disguise.
No revocation story. If a user can grant access but never see or revoke it, you've built consent theater. The "connected apps" screen is not optional polish, without it, a stolen refresh token or a bad actor app can hold access indefinitely.
Refresh tokens that never rotate. If a refresh token leaks, an attacker with no other access can mint fresh access tokens forever. Rotating the refresh token on every use (issue a new one, invalidate the old) means a stolen but unused refresh token gets silently invalidated the next time the legitimate client uses its copy, that's your tripwire.
Conflating consent scope with what the resource server enforces. It's not enough to show the user "read:transactions" on the consent screen, your resource server must actually reject calls for anything the granted token's scope doesn't cover. The consent screen is a promise; enforcement is what keeps it honest. Scopes get their own full treatment in Lesson 6.

Terms used.
Resource owner, the user who owns the data and grants access to it.
Client, the third party application requesting access (confidential: can hold a secret server side; public: cannot, e.g. mobile/SPA).
Authorization server, the service that authenticates the user, obtains consent, and issues tokens (this is you).
Resource server, the service that holds the protected data and validates tokens on incoming requests (often you too).
client id / client secret, the credentials issued at app registration time identifying and (for confidential clients) authenticating the third party app itself.
Authorization code, a short lived, single use code proving the user consented, exchanged server to server for tokens.
Access token, the short lived credential the client presents on API calls, scoped to the approved permissions.
Refresh token, a longer lived credential used to obtain new access tokens without re prompting the user.
Redirect URI, the exact, pre registered URL the authorization server is allowed to send the user back to with a code.
PKCE (Proof Key for Code Exchange), an extension letting public clients (which can't hold a secret) prove they're the same client that started the flow.
Scope, a named unit of permission (e.g. ) the user consents to and the resource server enforces. Full lesson: Scopes & Least Privilege (Tier 6).

Going deeper.
This lesson covers the authorization code flow, the right choice for any client with a backend or that can perform a redirect, which is almost every real integrator. There are other OAuth grant types (client credentials, device code) suited to different actor shapes (a server to server integration with no human user present, a TV or CLI with no browser); they're a different lesson's worth of tradeoffs, not covered here.
OpenID Connect (OIDC) layers an identity assertion (an ID token, who the user is) on top of this same flow, relevant if you ever let your OAuth system double as "sign in with you," but a distinct concern from delegated API access.
Once a user has granted access, your platform still needs to push changes to that data out to the integrator instead of making them poll, that's the webhooks out half of the platform, covered in its own lesson (cross reference: Webhooks Out, Tier 8, and the dedicated webhooks guide for signing and delivery guarantees).
Token introspection and revocation endpoints (letting a resource server or the client itself check "is this token still good?" or proactively kill one) are standardized (RFC 7662, RFC 7009) and worth adopting verbatim rather than inventing your own shapes, third party developers will already expect the standard field names.

Check yourself.
Why does the authorization code flow hand back a code in the browser redirect instead of the access token itself?
What's the difference in trust level between a client id and a client secret, and why does that difference matter for mobile apps?
A user revokes BudgetApp's access from your "Connected Apps" settings page. What specifically needs to happen server side for that revocation to actually take effect?
Why is a non expiring access token a design smell, given that you already have API keys for long lived program access?

Answers
The redirect happens through the user's browser, which is a comparatively exposed channel (history, referrer headers, proxies). A single use, short lived, otherwise worthless code limits what an interceptor can do with it. The actual token exchange happens server to server (client backend to your endpoint), authenticated with the client secret, out of the browser's reach, that's the channel that can safely carry a real, usable credential.
client id is public, it identifies the app and is safe to embed anywhere, including client side code. client secret authenticates the app itself and must stay confidential. Mobile apps and SPAs can't actually keep a secret confidential (the binary/JS can be inspected), so they're "public clients" and need PKCE instead of relying on a client secret to prove they're the legitimate app in the token exchange.
The access token(s) and refresh token(s) issued to that client for that user need to be invalidated (marked revoked in your token store, or short enough lived that they age out fast) so that subsequent API calls using them are rejected by the resource server, and the refresh flow can no longer mint new access tokens for that grant.
A non expiring access token loses the main safety property that distinguishes OAuth tokens from API keys, narrow blast radius from a short lifetime. If it never expires, a leaked token is a standing, revocation dependent liability indefinitely, just like an API key, except now it was minted through a flow designed to produce something safer.

TL;DR.
OAuth's authorization code flow lets a third party client act on a resource owner's behalf without the client ever holding the user's password.
Three actors: resource owner (user), client (third party app), authorization/resource server (you). Apps must be registered ahead of time (client id/client secret, allowed redirect URI, allowed scopes), no anonymous callers.
Flow: browser redirect to user authenticates and consents on your domain short lived single use code redirected back client's backend exchanges the code for tokens at, authenticating with its secret access token (short lived, scoped) + refresh token (longer lived) returned.
The code/token split exists because the code travels through the exposed browser channel; the real token exchange happens server to server.
Public clients (mobile, SPA) can't hold a secret confidentially, use PKCE instead of a static client secret.
Match redirect uri exactly; never wildcard or prefix match it.
Build a user facing "connected apps" page with real, immediate revocation, consent without revocation is theater.
Rotate refresh tokens on use as a leak tripwire; never issue non expiring access tokens.
Scopes are what turn "the app has access" into "the app has this much access", full treatment in Lesson 6.
This is the delegation front door to your platform; pushing data changes back out to connected apps without polling is the webhooks out lesson (Tier 8).


Part 10. Scopes And Least Privilege.

Scopes & Least Privilege.
An OAuth token that can do anything is a bug wearing a feature's clothes.

Tier: 6/10 Scopes & Least Privilege Lesson handle:

Intuition.

You handed a valet your car key. Not your house key, not your office badge, not the key to the safe deposit box, your car key, and only because you're standing right there watching them park it. If the valet company got breached tomorrow and every key they'd ever collected leaked, you'd want to know: could a stranger now get into your house? If the answer is no, it's because the key you gave out only opened one door.

That's what a scope is. When you built the OAuth app model in the last lesson, you gave third party apps a way to act on a user's behalf, but "act on a user's behalf" is dangerously vague until you say which behalf, for what. A scope is the sentence that finishes that thought. It's the difference between "this app can act as you" and "this app can read your calendar and nothing else, and the user watched us say so in plain English before they clicked Allow."

Least privilege is the discipline behind the mechanism: default to granting the smallest set of permissions that lets the integration do its job, and make it structurally awkward for an integrator to ask for more than they need. Not because you don't trust developers, because you don't trust breaches, and you can't un leak a token. If a token only ever had, a compromised integration is a bad afternoon. If it had full account access because nobody bothered to scope it, a compromised integration is a breach notification email to every one of your users.

What's actually happening.

Every API call made with an OAuth access token carries two layers of authorization that have to both say yes:
What the user could theoretically permit, their own role, plan tier, or account permissions inside your product.
What the user actually did permit for this specific app, the scopes attached to the token, decided at consent time.

The token's authority is the intersection of those two, never the union. A user who is themselves an admin with full account access can still install an integration and grant it only, the app then gets read only order access even though the user who authorized it could see everything. Scopes are a ceiling the user places on the app, not a grant of the user's own ceiling.

This means your authorization check at request time isn't just "is this token valid", it's "is this token valid, AND does it carry the scope this specific endpoint requires, AND does the user who granted it still have the underlying permission themselves." That third check matters more than people expect: if a user's role gets downgraded after they authorized an app, the app's token shouldn't suddenly retain access the user no longer has. Scopes are necessary but not sufficient; the user's live permissions are still the outer bound.

Where teams get this wrong is treating scopes as a checkbox UI feature bolted onto login, rather than as the actual authorization model enforced on every single endpoint. If your API has fifty endpoints and your scope check only covers ten of them, the other forty are running on ambient trust, "well, they got a valid token, so.", and that's the same unscoped blast radius problem you were trying to solve, just hidden one layer down.

Caption: a scope check is three gates, not one, token validity, granted scope, and the user's own live permission all have to pass.

The workflow (copy this).

Designing a scope system for a new API surface, in order:
Inventory your endpoints by data sensitivity and action type, not by feature name. Group them into read vs. write, and within that, by resource family (contacts, orders, billing, admin settings). This inventory is the raw material for scope names, don't design scopes before you've listed what they'll gate.
Name scopes as, and keep the resource granularity coarse enough to be memorable but fine enough to matter. and beat a single orders scope (which conflates read and write) and beat (which no integrator will ever request correctly). If you're unsure how fine to go, go coarser, you can always split a scope later; merging two scopes that integrators already depend on separately is a breaking change.
Separate genuinely dangerous actions into their own scopes, even if that means a scope with exactly one endpoint behind it. Deleting a customer, issuing a refund, changing billing plan, exporting all data, these deserve or on their own, never folded into a general scope, because you want the consent screen to say the scary sentence out loud.
Write the user facing scope description before you ship the scope, not after. If you can't describe in one sentence a non technical user will understand ("Create and update orders on your behalf"), the scope boundary is probably wrong. This description is what appears on the consent screen, it's the actual security control users interact with, so it needs to survive being read in three seconds by someone who wants to get back to what they were doing.
Enforce every scope at the endpoint, not just at the UI. Middleware that checks before the handler runs, on every route, with no route exempted by default. New endpoints should require an explicit scope declaration to even compile/register, missing scope declarations should fail loud, not fail open.
Design for incremental authorization from day one. Don't force an app to request every scope it might ever need at initial install. Let it request a minimal set up front, then ask for additional scopes later, in context, when the user is about to use a feature that needs them (see the pitfalls section, this one is easy to bolt on badly).
Version your scope list the way you version your API. Adding a new scope is safe. Renaming or removing one that integrators hold is a breaking change to their tokens, treat it with the same deprecation lifecycle rigor as an endpoint removal (that's rung 10's territory, but the seam starts here).

Produce the artifact.

Write the actual scope table you'd ship in your docs. Not a placeholder, the real list for a plausible API surface, since this is the artifact integrators will read before they write a line of code.

Then write the incremental authorization sequence for a concrete case: an app that starts with read only contact sync and later wants to add invoice creation.

Caption: incremental authorization means the consent screen only ever asks for what the user is about to use, when they're about to use it.

Pitfalls.
The "just give it admin scope" shortcut. Under deadline pressure, someone adds a new endpoint and gates it behind an existing broad scope instead of minting the right narrow one, because minting a new scope means updating docs, the consent UI, and the token issuance code. This is how a scope quietly starts also granting refund issuance. Every new endpoint needs its own scope decision, not an inherited one.
Confusing scopes with roles. A scope is what an app can do; a role is what a user can do. Trying to reuse your internal RBAC role names as OAuth scopes usually produces scopes too coarse for third parties (editor, admin) and too tied to your internal product structure to survive a redesign. Build the scope taxonomy separately, even if it starts by mirroring roles loosely.
Re requesting all scopes on every re auth. If a token expires or a refresh fails and your flow forces the user back through the entire original scope list instead of just refreshing the grant they already approved, you're needlessly re exposing the user to a full consent screen, and training them to click "Approve" without reading it, which erodes the value of consent screens for every app on your platform, not just this one.
Incremental authorization that isn't actually incremental. Some platforms implement "incremental" auth by silently escalating a token's scope server side when the app hits a 403, without a fresh, visible consent step. That's not incremental authorization, that's a scope bypass with extra steps. The user has to see and approve the new scope, every time, full stop.
No scope in the audit log. When something goes wrong with an integration, "which scope authorized this write" is the first question a support engineer or a user asks. If your access logs record the token ID but not the scopes it carried at time of use, you can't answer "did this app do something it wasn't supposed to be able to do", which is exactly the question least privilege exists to make answerable.
Common misconception: "We'll add scopes later once we see which integrations need fine grained access." Scopes are far easier to split than to retrofit. If you ship with one giant full access scope and integrators build against it, narrowing access later means either breaking every existing integration's token or leaving the door open forever for backward compatibility. Ship at least a read/write split from day one, even if you think you'll never need more.

Terms used.
Scope, a named permission string attached to an OAuth token that limits which API actions it can perform, independent of the underlying user's own permissions.
Least privilege, the design principle of granting the minimum access necessary to perform a task, and no more, by default.
Consent screen, the user facing prompt, shown during the OAuth authorization code flow, that lists the scopes being requested in plain language and asks the user to approve or deny.
Incremental authorization, requesting additional scopes after initial install, in context, only when the user is about to use a feature that needs them, rather than front loading every possible scope at first consent.
Scope check / enforcement, the server side logic, ideally centralized in middleware, that verifies a request's token carries a required scope before the handler executes.
Blast radius, the total set of actions and data a single leaked or compromised credential can reach; the quantity least privilege is designed to shrink.

Going deeper.
The OAuth 2.0 core specification (RFC 6749) defines scope as a space delimited, case sensitive string list negotiated between client and authorization server, it deliberately leaves scope naming and granularity entirely up to the API provider, which is why the design work in this lesson is yours to do, not something a spec hands you.
OAuth 2.0's incremental authorization pattern (used by large platform providers like Google's identity APIs) is the reference model for the "ask again, in context, when needed" flow, look at how a major provider structures its scope catalog and consent copy for a sense of the granularity that scales to thousands of third party integrators.
Once you're issuing scoped tokens, the natural next question is what happens when an integrator legitimately needs more access than any single scope grants for a batch job, that's where scope bundling or app level "scope sets" tied to a plan tier start to matter, and it connects directly to rung 7's per app quotas.

Check yourself.

Q1. A user with full admin access in your product authorizes a third party app and grants it only. Can that app's token ever be used to delete a customer record?

Answer
No. The token's authority is the intersection of what the user could permit and what they actually granted at consent time, not the user's own ceiling. Even though the user could delete customers themselves, the token only carries, so any endpoint requiring (or any write scope at all) must reject it with a 403, regardless of the user's underlying role.

Q2. Why is folding a dangerous action like refund issuance into an existing broad scope (say, ) a worse mistake than it looks?

Answer
Because the consent screen for never mentions refunds, so users approve refund issuance capability without ever seeing that sentence, and a leaked token for what looks like a routine order sync integration now carries the ability to move money. The fix is giving genuinely dangerous actions their own named scope even when only one endpoint sits behind it.

Q3. What's wrong with a platform that silently upgrades a token's scope server side the moment an app's request hits a 403, instead of sending the user back through consent?

Answer
That's a scope bypass, not incremental authorization. The entire value of scopes comes from the user seeing and approving each grant of new capability. Auto escalating access without a visible consent step means the app effectively decides its own permissions, which defeats the point of asking in the first place.

Q4. Your access logs record which token made a request but not which scopes that token carried at the time. Why does this matter during an incident?

Answer
Without the scope recorded per request, you can't answer "was this action within the app's authorized boundary or outside it" after the fact, which is the exact question an audit needs answered when investigating whether an integration behaved correctly or was compromised/misused.

Q5. Why is it safer to launch a new API with even a coarse read/write scope split than with one single full access scope, even if you're confident you won't need fine grained scopes soon?

Answer
Splitting a scope later than you should is easy; narrowing an existing single scope that live integrations already depend on is a breaking change, you either break every existing token or leave the old broad grant permanently available for backward compatibility, defeating the narrowing. Starting with at least a minimal split costs little and preserves your ability to add finer scopes later without breaking anyone.

TL;DR.
A scope is what an app can do with a token; it's always the intersection of the user's own permissions and what they granted at consent, never a grant of the user's full access.
Name scopes, coarse enough to be memorable, fine enough that dangerous actions (delete, refund, billing changes) get their own scope rather than riding along in a broad one.
Write the plain language consent screen description for a scope before shipping it, if you can't explain it in one sentence, the boundary is probably wrong.
Enforce scopes centrally at every endpoint via middleware; a scope system with unscoped endpoints is ambient trust wearing a security label.
Support incremental authorization: request minimal scopes at install, ask for more in context later, visibly, through a real consent step, never a silent server side escalation.
Scopes are far easier to split later than to retrofit, launch with at least a read/write split even if you don't yet need fine granularity.
Log the scopes a token carried per request; without that, incident response can't tell authorized action from overreach.
Removing or renaming a scope integrators already hold is a breaking change, govern it like an API version deprecation.


Part 11. Limits And Quotas.

Limits & Quotas.
One noisy integrator should never be able to degrade the API for everyone else, limits are how you sell reliability, not just access.

Tier: 7/10 Limits & Quotas Lesson handle:

Intuition.

Picture your public API as a single kitchen serving many restaurants. Each restaurant (integrator) sends in orders (requests) through the same door. If one restaurant starts sending a thousand orders a minute because their code has a retry bug, and you have no system for managing the flow, every other restaurant's food comes out late or not at all. The kitchen didn't get slower for everyone on purpose, it just has no notion of "your turn is up" for any single customer.

Rate limits and quotas are that notion. They are the mechanism by which a shared, finite resource (your servers, your database, your third party API costs) gets divided fairly among unrelated parties who don't know or trust each other and can't coordinate among themselves. You, the platform operator, are the only party positioned to enforce fairness, because you're the only one who can see all the orders at once.

This is a different problem than everything before it in this guide. Public Contract (number 2) was about designing a surface strangers can use. API Keys (number 3) and OAuth (number 5) were about proving who's asking. Scopes (number 6) were about what they're allowed to touch. Limits and quotas are about how much, how fast, protecting the shared resource itself, independent of who's asking or what they're asking for.

What's actually happening.

Two related but distinct mechanisms usually get bundled under "limits," and conflating them causes real confusion for both API designers and integrators:

Rate limits are about velocity, how many requests in how much time. They protect your infrastructure from being overwhelmed in a burst. A rate limit resets continuously (or on a short rolling window): if you're rate limited at 2:00:05pm, you might not be by 2:00:10pm.

Quotas are about volume over a billing or plan period, how many requests, records, or units of some resource (emails sent, images processed, seats used) an account gets before the meter runs out. A quota resets on a long, predictable cadence, daily, monthly, and running out usually means "come back tomorrow" or "upgrade your plan," not "wait ten seconds."

Both exist because "unlimited" is a promise you can't actually keep once your API has more than one customer. Every plan tier you sell is, underneath, a limits configuration: free tier gets 100 requests/day and 1 req/sec; paid tier gets 100,000/day and 20 req/sec; enterprise gets a negotiated number and a dedicated pool. The pricing page and the rate limiter are the same document viewed from different angles.

The failure mode that makes this tier necessary is the "noisy neighbor" problem. Without per app or per key isolation, one integrator's bug, traffic spike, or intentional abuse consumes capacity that other integrators paid for or were promised. A single shared budget with no partitioning is not a limits system, it's a system waiting for one bad actor to take everyone else down. The core engineering decision in this lesson is: limits must be scoped to the smallest unit you can attribute traffic to, per API key, or per OAuth app, not just per account and never globally.

There's a second, quieter failure mode: dishonest or unhelpful 429 responses. Returning a bare "429 Too Many Requests" with no other information forces every integrator to guess at your limits by trial and error, which produces more retries, more jitter, more load, the opposite of what the limit was protecting against. A limits system that doesn't tell the caller when they can try again and what limit they hit isn't actually solving the noisy neighbor problem; it's just moving the chaos from your servers into your integrators' retry loops.

Every request is checked against two independently scoped budgets, a fast resetting rate limit and a slow resetting quota, and a rejection always explains which one and when it clears.
Common misconception: "Rate limit" and "quota" are the same thing with different numbers. They're not, a rate limit protects against bursts (too fast), a quota protects against totals (too much). An integrator can be well within their monthly quota and still get rate limited for sending 500 requests in one second; conversely they can be trickling requests slowly and still hit a quota because the calendar month is nearly over. Good API docs describe both, separately, with separate headers.

The workflow (copy this).
Decide the attribution unit. Limits must key off something the caller controls and you can distinguish, almost always the API key or OAuth app/token, sometimes layered with account level ceilings above that. Never limit only at the account level if a single account can issue multiple keys or authorize multiple OAuth apps, that reintroduces the noisy neighbor problem one level up.
Pick your algorithm, and pick it deliberately. Common choices:
Fixed window (e.g., "100 requests per calendar minute"), simplest to implement and explain, but allows bursts at window boundaries (200 requests across the boundary of two adjacent windows).
Sliding window, smooths out the boundary burst problem, moderate implementation cost.
Token bucket / leaky bucket, allows short bursts up to a bucket size while enforcing a steady average rate; this is what most production API gateways use because it matches how real traffic behaves (bursty, not uniform).
You don't need to invent this yourself, this is exactly what API gateway products and rate limiting middleware exist for. The decision that matters is which shape of traffic you want to allow, not the implementation.
Map limits to plans, not to code paths. The rate limit and quota numbers should live in your billing/plan configuration, not hardcoded per endpoint. "Free tier: 60 req/min, 10k req/day. Growth tier: 300 req/min, 250k req/day." This makes the limits legible to sales, support, and the integrator reading your pricing page, and keeps engineering from having to redeploy code to change a number.
Choose per endpoint weighting if your endpoints have wildly different costs. A and a that kicks off a ten second job should not cost the same "1 request" against the budget. Either give expensive endpoints their own separate, smaller budget, or use a weighted cost system (this request costs 5 units, that one costs 1). Don't over engineer this on day one, a flat per request limit is a fine start; introduce weighting only once you observe a specific endpoint being disproportionately expensive.
Return honest, structured 429s. At minimum:
HTTP (or /plan specific code if it's a hard quota cutover, not a transient limit, be consistent about which)
A header (seconds or HTTP date) telling the caller exactly when to retry
Rate limit headers on every response, not just 429s, so well behaved clients can self throttle before they ever get rejected, commonly, (naming varies by API; pick names and document them, don't invent silently)
A response body explaining which budget was exceeded (rate vs. quota) and, for quota, when it resets and how to get more (upgrade link, contact sales)
Expose remaining budget proactively. Sending on successful responses lets good clients back off before they're ever rejected. This is the single highest leverage thing you can do to reduce the number of 429s your support team has to explain, it turns the limit from a wall integrators hit blind into a gauge they can watch.
Decide what happens at quota exhaustion versus rate limit rejection, and make the two feel different to the caller. A rate limit is "slow down, try again in a few seconds", transient, self correcting, no human action needed. A quota exhaustion is "you're done until date unless you upgrade", it should point at a concrete next step (upgrade page, contact link), because the integrator's own retry loop cannot fix it.
Log and alert on limit adjacent behavior, not just outright rejections. An integrator who is consistently at 95% of quota by day 20 of the month is a support conversation and an upsell opportunity waiting to happen, not a fire. Track this as a business signal, not only an ops one.

Produce the artifact.

Write a short Limits & Quotas policy doc (one page) that an integrator facing engineer or support person could use without escalating. Include:
Attribution unit: what identity limits are scoped to (API key? OAuth app? account?), state it explicitly, don't leave it implied.
A table mapping plan tier rate limit quota. Example shape (fill with your own real numbers, don't fabricate):
The exact 429 response shape, headers and JSON body, with a real example payload.
What is not rate limited (health check endpoints, webhook delivery receipts, etc., if anything is exempt, say so explicitly, because integrators will ask).
Escalation path: who an integrator emails when they believe their limit is wrong or need a temporary bump, and who internally owns raising limits case by case.

This artifact does two jobs at once: it's the spec your engineers build the limiter against, and, lightly reformatted, it's the docs page integrators read when they're debugging a 429 at 2am. If you can't produce a straight answer for every row above, the limiter isn't ready to ship.

Pitfalls.
Limiting only at the account level. If one account can spin up multiple API keys or authorize multiple OAuth apps, account level only limits just move the noisy neighbor problem inside the account instead of solving it. Always have a per key or per app floor.
Silent 429s with no explanation. A bare 429 forces guess and check behavior from every integrator, which multiplies your load instead of reducing it. Always include and a reason.
Different limits for the same tier on different endpoints, undocumented. If is limited more aggressively than because it's expensive, that's fine, but it has to be documented per endpoint, or integrators will build against the loosest endpoint they tested and get blindsided in production by a stricter one.
Treating rate limits and quotas as the same knob. Conflating them in your docs or your error responses means integrators can't tell "back off for a few seconds" from "you're done for the month", and they'll write retry logic that hammers a quota wall thinking it's a transient rate limit.
No visibility into remaining budget until you're already rejected. Forces integrators to build their own shadow tracking of your limits from observed 429 patterns, which is slower and less accurate than you just telling them via headers.
Changing limits without warning. Tightening a limit on a live plan tier is a breaking change to anyone running close to it, treat it with the same care as an API version change (see Versioning, number 10): announce it, ideally grandfather existing high usage integrators, and give notice.
Sizing limits off guesses instead of real capacity testing. A limit that's actually higher than your infrastructure can sustain isn't a limit, it's a false promise that fails during your worst traffic moment, the exact time you can least afford it. Load test the number before you publish it.
No path for legitimate high volume integrators. If your only lever is "upgrade to the next public tier," you'll lose integrators whose legitimate use case sits between two tiers. Enterprise/negotiated limits with a real human escalation path aren't a nice to have at scale, they're how you keep your best integrators instead of pushing them to a competitor with a more flexible API.

Terms used.
Rate limit, a cap on request velocity over a short, continuously resetting window (e.g., requests per second/minute).
Quota, a cap on total volume over a longer, fixed cadence period (e.g., requests per day/month), tied to a plan.
Attribution unit, the identity a limit is scoped to: typically the API key or OAuth app, sometimes the account.
Fixed window / sliding window / token bucket, algorithms for enforcing a rate limit, differing in how they handle bursts at window boundaries.
Noisy neighbor, a single integrator whose traffic degrades service for others sharing the same unpartitioned resource.
429 Too Many Requests, the HTTP status code conventionally used to signal a rate limit or quota rejection., an HTTP header telling the caller how long to wait before retrying a rejected or throttled request.
Overage, usage beyond a plan's included quota; handled by hard stopping, soft capping with alerts, or billing extra, depending on your plan design.

Going deeper.
Read your API gateway or infrastructure provider's documentation on rate limiting algorithms (token bucket vs. sliding window) before building a limiter from scratch, this is a well trodden problem and most platforms (cloud load balancers, API gateway products, reverse proxies) have a battle tested implementation you can configure rather than write.
Cross reference Webhooks Out (number 8), webhook delivery has its own retry and rate behavior distinct from inbound API limits; don't assume the same limiter design applies to both directions.
Cross reference The OAuth App Model (number 5), if limits are scoped per OAuth app rather than per end user, decide explicitly whether many end users behind one app share that app's single budget (usually yes, and integrators need to know this so they can request higher limits before they build a consumer facing product on top of your API).
Cross reference Versioning & the Long Game (number 10), changing published limits is a compatibility affecting change and deserves the same notice period as a breaking API change.

Check yourself.

Questions
What's the functional difference between a rate limit and a quota, and why does conflating them in your docs or error messages hurt integrators?
Why is limiting only at the account level insufficient once an account can create multiple API keys or authorize multiple OAuth apps?
Name at least three pieces of information an honest 429 response should include, beyond the bare status code.
Why should you expose remaining budget headers on successful responses, not just on 429s?
Give one concrete reason a fixed window rate limiter can let more traffic through than its stated limit implies.

Answers
A rate limit governs velocity (requests per short window, resets continuously) and protects against bursts overwhelming infrastructure. A quota governs volume over a billing period (resets daily/monthly) and protects against total resource consumption tied to a plan. Conflating them means integrators can't tell a transient "slow down" from a hard "you're done until next month," so they build retry logic that's wrong for one of the two cases.
Because the account is no longer the smallest unit traffic can be attributed to, a single account with five API keys or five authorized OAuth apps can still let one misbehaving key or app starve the others, just now inside the account instead of across accounts. Limits need to be scoped to the smallest attributable identity.
Any three of: the HTTP status/Retry After header, which budget was exceeded (rate vs. quota), when it resets, and, for quota, how to get more (upgrade path or contact link).
Because it lets well behaved clients self throttle before being rejected, turning the limit into a gauge integrators can watch rather than a wall they hit blind, this reduces the number of 429s and support tickets overall.
A fixed window resets at a hard boundary (e.g., top of each minute), so a client can send the full limit right before the boundary and the full limit again right after, achieving nearly double the intended rate across the two second span straddling the boundary, a sliding window or token bucket avoids this.

TL;DR.
Rate limits cap velocity (short, resetting window); quotas cap volume (long, plan tied period), they are different mechanisms and need different docs, different headers, different error framing.
Scope limits to the smallest attributable identity, API key or OAuth app, never account only, or one bad key/app inside a good account can still starve the rest.
Plan tiers and limits configuration are the same document viewed two ways: your pricing page should be derivable from your limiter's config, and vice versa.
Every rejection must be honest: status code, which budget was exceeded, and how to get more.
Expose remaining budget headers on successful responses too, so integrators self throttle instead of guessing.
Weight expensive endpoints differently from cheap ones once you see real cost skew, don't pre optimize this on day one.
Load test your published limits against real infrastructure capacity before publishing them, a limit your servers can't actually sustain is a false promise.
Changing published limits is a compatibility affecting change; give notice the way you would for an API version change.
Have a real, human staffed escalation path for legitimate high volume integrators who don't fit your public tiers.


Part 12. Webhooks Out.

Webhooks Out.
The outbound half of your platform: instead of integrators asking you "anything new?" every few seconds, you tell them the moment something happens.

Tier: 8/10 Webhooks Out Lesson handle:

Intuition.

Every API you've built so far in this guide answers questions integrators ask. They send a request, you send a response. That's the inbound half of the platform, GET this resource, POST that action, all initiated by them.

But a huge class of integrations don't want to ask questions. They want to know things as they happen. A payment succeeded. A shipment left the warehouse. A subscription was cancelled. An integrator building on your platform could poll every 10 seconds forever, but that's expensive for them, expensive for you, and always a little bit late. What they actually want is for you to call them.

That's a webhook: an HTTP request your server makes to a URL the integrator gave you, carrying a payload that describes something that just happened in your system. It inverts the direction of the API. You go from being a server that only responds to being a client that also initiates. That inversion is why webhooks are hard, you're now making outbound HTTP calls to arbitrary third party servers you don't control, over a network that fails in every way networks fail, and you have to do it reliably enough that integrators trust it more than polling.

If you've read the companion webhooks guide in this workspace, you already know the receiving side of this contract, how to verify a signature, respond fast, and handle duplicates. This lesson is the mirror image: you are now the sender. Everything that guide told integrators to expect from other platforms, you now have to actually build.

What's actually happening.

A webhook system has four moving parts, and almost every bug in production traces back to conflating two of them.

1. Events. Something happened inside your system that's worth telling the outside world about, payment.succeeded, subscription.cancelled, invoice.updated. An event is a fact, timestamped and immutable. You typically write it to a durable event log or outbox table in the same transaction as the state change that caused it, so the event can never be "lost" between the state change committing and the notification being queued.

2. Subscriptions. An integrator's app registers a webhook endpoint URL and tells you which event types it cares about. This is per app (or per account, depending on your model) configuration: "send order.shipped events for account X to."

3. Delivery attempts. For each event that matches a live subscription, you make an HTTP POST to the subscriber's URL with a signed payload. This is the part that fails constantly, DNS hiccups, TLS handshakes, 500s, timeouts, integrators redeploying their server at exactly the wrong moment. Delivery attempts are logged separately from events, because one event can generate many attempts (retries) across many subscribers.

4. Delivery guarantee. You promise at least once delivery, not exactly once. That single word, "at least once", is the load bearing design decision of this whole lesson, and it's worth sitting with why.
Common misconception: "At least once" sounds like a bug you should fix. New API designers often try to build "exactly once" delivery. You can't, not over a network with retries. If you send a request and get no response (timeout, connection reset), you cannot distinguish "the receiver never got it" from "the receiver got it, processed it, and the response was lost." The only safe move is to retry. Retrying means the receiver might get the same event twice. So the honest, buildable guarantee is at least once delivery plus an idempotency key, and you push deduplication to the one party who can actually do it cheaply, the receiver, who can check "have I seen this event ID before?" This is why every well designed webhook payload includes a stable, unique event ID: it's not decoration, it's the mechanism that makes the whole guarantee work.

Here's the event's journey from state change to delivered webhook:

Takeaway: the event is durable the moment the state change commits, delivery is a decoupled, retryable process that happens afterward, not part of the original request.

Notice what's not in that diagram: the original API request or user action that caused the order status change never waits for delivery. This is the second thing new builders get wrong, trying to deliver the webhook synchronously, inline with the triggering request. If you do that, your checkout endpoint's latency (and reliability) becomes hostage to some integrator's slow or broken server. Always write the event, commit, return to your caller, and let a background worker handle delivery. The event log is the seam that decouples "something happened" from "someone was told."

Signing: proving the request came from you.

Because you're now the one making outbound calls to a URL a third party controls, the receiver needs a way to know the request genuinely came from you and wasn't forged by anyone who guessed their webhook URL. You sign every payload with a secret unique to that subscription (usually generated when the webhook endpoint is registered) and send the signature as a header, typically something like:

The signature is an HMAC over the timestamp and raw request body, computed with the subscription's signing secret. Including the timestamp lets the receiver reject old requests (defends against replay of a captured payload), and using the raw body (not a re serialized version) avoids the classic bug where whitespace or key ordering differences make a legitimate signature fail to verify. This is the sending side mechanics behind everything the webhooks receiving guide tells integrators to check.

Retry policy: honest backoff, not infinite hope.

A subscriber's endpoint will be down sometimes, deploys, outages, bugs on their end. Your retry policy needs to balance "give them a real chance to recover" against "don't hammer a dead endpoint forever" and "don't let one slow integrator's failures pile up and starve your delivery workers for everyone else."

The standard shape is exponential backoff with a cap and a maximum attempt count (or a maximum total retry window, e.g. 24 72 hours), after which the event is marked as permanently failed and, critically, surfaced to the integrator somewhere they'll actually see it (a dashboard, a digest email), not silently dropped.

Takeaway: retries are bounded and end in one of three terminal states, every event's fate is knowable, not an infinite background loop.

Two response code decisions matter here and are easy to get backwards:
A 4xx from the subscriber (other than 429) usually means "this request is malformed for me and will never succeed", e.g., they returned 410 Gone because they deleted the endpoint. Retrying that forever wastes effort on both sides. Some platforms still retry 4xx a few times in case it was transient (a bad deploy that self heals), but they don't retry it with the same aggression as a 5xx.
A 5xx or timeout is "I'm having a bad moment, try again", that's exactly what retry with backoff exists for.
A 429 from the subscriber means they're asking you to slow down, respect it, back off harder than your default schedule.

Fan out: one event, many subscribers.

A single event (say, invoice.paid) might need to go to every app that's subscribed to that event type for that account, your own internal analytics pipeline, a third party accounting integration, an internal Slack notifier. This is a fan out problem, and it's why delivery attempts are tracked per (event, subscription) pair, not per event. One slow or failing subscriber must never block or delay delivery to the others. This is also where per integrator isolation matters (echoing the isolation principle from the Limits & Quotas rung): one integrator's broken endpoint retrying for three days should not consume delivery worker capacity that the other 500 integrators are relying on. Separate queues or rate limited worker pools per subscriber are the usual fix.

The workflow (copy this).

A practical sequence for standing up outbound webhooks on an existing public API:
Model events as first class rows, written in the same transaction as the state change they describe. Include a globally unique, stable event ID (e.g., a ULID/UUID) at creation time, this ID is what makes at least once safe for consumers.
Version your event payload shape the same way you version your API surface (see the Versioning & the Long Game rung), a type field like order.shipped and an explicit schema per type, so you can add new event types without breaking existing subscribers.
Build a subscription model: endpoint URL, list of event types, a per subscription signing secret, and a status (active/paused/disabled). Let integrators manage this via API or dashboard, and let them verify the endpoint (e.g., a challenge/response or a test ping button) before you start sending real traffic to it.
Decouple delivery from the triggering request. Enqueue a delivery job per (event, matching subscription) pair; never call the subscriber's URL inline with the user facing request that created the event.
Sign every payload with HMAC SHA256 (or your platform's chosen algorithm) using the subscription's secret, over a timestamp + raw body, sent as headers alongside the request.
Set a tight outbound timeout (a few seconds) on the delivery HTTP call itself, you are not going to let a hung subscriber tie up your worker pool.
Implement bounded exponential backoff with a max attempt count or max retry window, differentiating retryable failures (timeouts, 5xx, connection errors) from non retryable ones (4xx other than 429).
Log every delivery attempt (timestamp, response code, latency, error) and expose it to the integrator, a webhook delivery log in your dashboard is one of the highest leverage developer experience investments you can make, because "did my webhook fire?" is the number 1 support question you'll get.
Provide a manual redelivery mechanism, integrators will have bugs, deploy broken endpoints, or want to backfill after downtime. Letting them redeliver a specific event (or a range) from your dashboard turns a support ticket into a self serve click.
Alert yourself, not just them, on sustained failure, if a subscription has failed its last N consecutive attempts, consider auto pausing it (with notification) so you're not burning worker capacity on a dead endpoint indefinitely.

Produce the artifact.

Write a one page Webhook Delivery Policy for your platform, this is the doc integrators will actually read, and the doc your own team will argue about internally when someone asks "why didn't my webhook fire." Cover:
Event catalog: list your event types (e.g., order.created, order.shipped, order.cancelled) with a one line description and their payload's stable fields.
Delivery guarantee: state plainly "at least once, not exactly once, deduplicate using the id field on each event."
Signing: which header carries the signature, which algorithm, what's included in the signed content (timestamp + body), and a short verification code snippet.
Retry schedule: the actual backoff intervals and the cutoff (attempt count or time window) after which you give up and how the integrator finds out.
Ordering: state whether you guarantee ordering (most platforms explicitly do not guarantee events arrive in the order they occurred, because retries can reorder delivery), tell integrators to use timestamps/sequence fields in the payload if order matters to them, not arrival order.
Timeout: how long you wait for their endpoint to respond before counting it as a failed attempt.
Redelivery: how an integrator can manually trigger a redelivery of a specific event.

Keep it to one page. This document is the contract that lets an integrator build against your webhooks without ever having to email you "does this retry?"

Pitfalls.
Delivering inline with the triggering request. The instant you call synchronously inside your checkout/order update handler, that integrator's downtime becomes your downtime. Always queue it.
Treating "exactly once" as achievable. It isn't, over a network with retries. Design for at least once + idempotency keys from day one; retrofitting dedup semantics onto integrators after they've built assuming exactly once is a painful migration for everyone.
No bound on retries. Retrying forever against a permanently dead endpoint quietly consumes capacity and never resolves. Always have a terminal failure state and surface it.
Signing the parsed/re serialized body instead of the raw bytes. JSON re serialization can reorder keys or change whitespace, silently breaking signature verification on the receiver's end for reasons that have nothing to do with security.
No delivery log visible to the integrator. "Did you send it?" becomes an unresolvable support ticket without one. This is consistently one of the highest value, lowest effort dashboard features you can ship.
Treating arrival order as event order. If event A happened before event B but B's delivery succeeds on the first try while A is stuck retrying, the integrator receives B first. Don't promise ordering you can't guarantee; give them a timestamp or sequence number and let them sort.
One slow subscriber starving the delivery queue for everyone else. Without per subscriber isolation (separate queues, capped concurrency, circuit breakers), a single integrator's broken endpoint can degrade delivery latency platform wide.
Forgetting a way to pause or disable a subscription. Integrators go on vacation, migrate infrastructure, or shut down old endpoints. Without a pause/disable path, their dead endpoint keeps generating retry noise (and alert fatigue) on both sides.
Skipping endpoint verification at registration time. Letting anyone register a URL as a webhook target without proving they control it opens you up to using your platform as a vector to hammer or probe third party servers (SSRF adjacent risk), verify ownership before sending real traffic.

Terms used.
Webhook, an HTTP callback: your platform makes an outbound POST to a URL an integrator registered, carrying data about an event.
Event, an immutable record of something that happened in your system, with a stable unique ID, a type, and a payload.
Subscription, an integrator's registration of an endpoint URL plus the event types they want delivered to it.
At least once delivery, the guarantee that an event will be delivered one or more times, never zero, but possibly more than once; requires the receiver to deduplicate.
Idempotency key, here, the event's unique ID, used by the receiver to recognize and discard a duplicate delivery.
HMAC signature, a keyed hash over the request (timestamp + body) that proves the payload came from you and wasn't tampered with in transit.
Exponential backoff, a retry schedule where the wait between attempts grows (e.g., 1m, 5m, 30m, 2h.) instead of retrying at a fixed interval.
Fan out, delivering a single event to multiple independent subscribers.
Dead letter / failed exhausted state, the terminal state an event enters after exhausting its retry budget without a successful delivery.
Endpoint verification, proving an integrator actually controls a URL before you start sending real event traffic to it.

Going deeper.
Read the companion webhooks guide in this workspace for the receiving side of this exact contract, signature verification, fast ack + async processing, and dedup on the consumer's end. Sending and receiving are two lessons about the same wire format; read both to see the full round trip.
Revisit the Limits & Quotas rung, the per integrator isolation principle there (one bad actor can't starve the rest) applies just as directly to your delivery worker pool as it does to your inbound API.
Revisit Versioning & the Long Game, event payload shapes need the same additive change discipline as your REST resources, because integrators parse them just as rigidly.

Check yourself.

Answers
Why is "exactly once" delivery not achievable over a network with retries, and what do you build instead?
You can't distinguish "the receiver never got the request" from "the receiver got it and processed it, but the response was lost", both look identical (a timeout) to the sender. Retrying is the only safe response to that ambiguity, which means duplicates are possible. You build at least once delivery with a stable event ID, and let the receiver deduplicate using that ID.
Why must webhook delivery be decoupled from the request that triggered the underlying event?
Because delivering inline makes your API's latency and reliability hostage to a third party server you don't control. Write the event durably in the same transaction as the state change, return to the caller immediately, and let a background worker handle delivery and retries.
What's the difference in how you should treat a 5xx response versus a 4xx response from a subscriber's endpoint?
A 5xx or timeout signals a transient problem on their end, retry with backoff. A 4xx (other than 429) usually signals the request itself is permanently wrong for that endpoint (e.g., it was deleted, returning 410), retrying it indefinitely wastes effort, so it's typically retried less aggressively or not at all, and marked failed sooner.
Why shouldn't integrators rely on webhooks arriving in the order the events occurred?
Because retries can cause a later event to be delivered successfully before an earlier event that's still working through its retry schedule. Delivery order isn't event order unless you explicitly design and promise ordering guarantees (most platforms don't). Integrators should use a timestamp or sequence field in the payload, not arrival order.
What single header/field, present in almost every well designed webhook payload, is the mechanism that makes at least once delivery safe to build on?
A stable, unique event ID, it lets the receiver recognize "I've already processed this one" and discard duplicates from retried deliveries.

TL;DR.
Webhooks are the outbound half of your platform: you push events to integrator registered URLs instead of making them poll you.
You can only promise at least once delivery, never exactly once, so every event needs a stable unique ID and integrators must deduplicate.
Write events durably (same transaction as the triggering state change) and deliver them via a decoupled background worker, never inline with the request that caused the event.
Sign every payload (HMAC over timestamp + raw body) so receivers can trust the request actually came from you.
Use bounded exponential backoff; differentiate retryable failures (timeouts, 5xx) from non retryable ones (4xx other than 429); always have a terminal failed state.
Don't guarantee delivery order, give integrators a timestamp/sequence field instead.
Isolate subscribers from each other in your delivery infrastructure so one broken endpoint can't degrade delivery for everyone.
Ship a delivery log and manual redelivery in your dashboard, "did my webhook fire?" is the highest frequency support question you'll get, and self serve answers save both sides a ticket.
Publish a one page Webhook Delivery Policy covering the event catalog, signing, retry schedule, ordering, timeout, and redelivery, this is the contract integrators build against.


Part 13. Developer Experience.

Developer Experience.
The product around the API: a seeded sandbox, SDKs, reference docs, quickstarts, and a changelog that shorten time to first call.

Tier: 9/10 Developer Experience Lesson handle:

Intuition.

You've now built a real platform: a well designed public contract (Lesson 2), keys and rotation that keep it safe (Lessons 3 4), OAuth for third party apps (Lesson 5), scopes that keep access narrow (Lesson 6), quotas that keep it fair (Lesson 7), and webhooks that push events out instead of forcing integrators to poll (Lesson 8). The API itself is done.

Almost nobody will succeed with it anyway.

Not because the API is bad, because the API is not the product. The product is the experience of going from "I want to integrate with this" to "my code just did the thing" without ever needing to ask you a question. That experience is called developer experience, or DX, and it lives entirely in the layer around the API: the docs someone reads first, the sandbox they test against, the SDK that hides your HTTP quirks, the quickstart that gets them a working call in minutes, and the changelog that tells them what changed before it breaks their integration.

Think of it like the difference between handing someone a box of car parts with a schematic, versus handing them a car with a manual, a full tank of gas, and a test track to practice on before they drive it on the highway. Both technically "let them drive somewhere." Only one of them will actually get used.

The insight that separates a mediocre platform team from a great one: every hour you spend on DX is an hour you get back, multiplied, in support tickets you never receive. A confused integrator doesn't fail quietly, they open a ticket, or they give up and churn, or worst of all, they guess wrong and ship a bug against your API that they blame on you. DX work is the leverage point of the whole lesson ladder: it's where all the correctness of Lessons 1 8 actually gets delivered to a human trying to hit a deadline.

What's actually happening.

Every new integrator walks a path from zero knowledge to a working integration. Call it time to first call (TTFC): the number of minutes between "I found your docs" and "I got a real, successful response from your API." TTFC is the single number that best predicts whether someone finishes integrating with you or bounces to a competitor, files a support ticket, or just gives up.

Everything in this lesson exists to shrink TTFC without you personally being in the loop for each developer. That's the constraint that makes this hard: you cannot pair program with every integrator. The docs, sandbox, SDKs, and quickstart have to do the explaining for you, at 2am, to someone whose first language may not be yours, who has never talked to anyone on your team, and who is going to make assumptions about how your API works based on partial reading. Your job is to make the correct assumption also the easy one.

There are five pieces working together:

1. The sandbox. A separate, safe environment where nothing an integrator does has real world consequences, no real charges, no real emails sent, no real data mutated in a way that matters. Test API keys (Lesson 3) point here. Critically, a sandbox that starts empty is nearly useless: a developer's first move is to call or equivalent, and if it returns, they've learned nothing about your data shapes, pagination, or edge cases. A seeded sandbox, pre populated with realistic looking sample data covering the interesting cases (a customer with no orders, one with a failed payment, one with a cancelled subscription), lets someone explore your API's real shape before they've written a line of code that creates anything.

2. SDKs (client libraries). Thin wrappers, usually one per popular language, that turn "construct an HTTP request, set headers, serialize JSON, handle retries, parse errors" into a native function call. An SDK is not a different API, it's the same API with the friction sanded off. Handled well, it also encodes your best practices (retrying 429s with backoff, verifying webhook signatures, refreshing OAuth tokens) so integrators get those for free instead of getting them wrong.

3. Reference docs. The exhaustive, structural description of every endpoint, parameter, field, error code, and enum value. This is not where people start, it's where they go when they already know roughly what they want and need the precise contract. Good reference docs are generated from or checked against your actual API definition (commonly an OpenAPI/Swagger spec) so they can never silently drift from reality. Reference docs that lie are worse than no reference docs, because they cost the integrator the time of trusting them first.

4. The quickstart. A single, short, opinionated path, "do exactly these five things in this order and you'll have a working integration", aimed at the very first five minutes. Not comprehensive, not covering every option, just the shortest correct path to one real success. The quickstart's job is to produce a single early win, because a developer who has made one real API call successfully will push through friction later; a developer who is still failing on step one after twenty minutes will leave.

5. The changelog. The record of what changed, when, and whether it's breaking. This is what lets an integrator trust you enough to build against you at all, because it's the mechanism by which they find out about a change before it silently breaks their production system. It's the connective tissue to Lesson 10 (Versioning): a versioning policy is a promise, and the changelog is where you keep it visible.

These five pieces aren't independent features you build once, they're a single system where each part reduces the burden the others have to carry. A great quickstart plus a seeded sandbox means the reference docs only need to be correct, not persuasive. A great SDK means the reference docs' HTTP level detail (headers, status codes) matters less because most people never touch it directly. Skimp on any one piece and burden shifts onto the others, and eventually onto your support inbox.

Takeaway: every fork in this path where DX is weak routes the developer straight into your support queue instead of into production.
Common misconception: "We'll build the SDK and sandbox after launch, once we have real users to justify the investment." In practice, the developers who show up in the first weeks after a public API launch are disproportionately the impatient, high value ones, engineers evaluating you against a competitor, or people on a deadline. They form their first impression before you "get around to" DX, and that impression is sticky. DX is not polish you add after the product proves itself; for a platform, DX is the product, on day one.

The workflow (copy this).

This is the sequence for standing up (or auditing) developer experience for a public API, in priority order, do these roughly in order, because each layer assumes the one before it exists.
Instrument time to first call before you optimize it. You cannot improve what you don't measure. At minimum, log the timestamp of account/key creation and the timestamp of the first successful API call per integrator. If you can't measure TTFC today, that's finding number 1, fix it before writing more docs.
Stand up the sandbox first, seeded, before writing a single doc page. Decide what "realistic" sample data means for your domain (a handful of records covering the normal case and the two or three edge cases every integrator will eventually hit, empty states, error states, pagination boundaries). Sandbox and production should use the same API shape; the only difference is consequence free data and clearly non live test keys (Lesson 3's sk test vs sk live prefix pattern is exactly for this).
Write the quickstart as a single unbroken path, then time yourself running it cold. Pick the single most common integration goal (e.g., "create a customer and charge them," "receive your first webhook"). Write the minimum steps to do that one thing, in order, with copy pasteable code. Then literally run it yourself, from a clean environment, with a stopwatch. If it takes you longer than about 10 minutes, or if you have to skip a step because "that part's obvious," the quickstart isn't done.
Generate reference docs from your actual API definition, don't hand write them from memory. If you have an OpenAPI spec, generate the reference from it so a docs update requires an API definition update, not a separate manual edit someone forgets to make. If you don't have a machine readable spec yet, writing one is now worth doing for this reason alone, independent of anything else.
Build (or generate) SDKs for your top two or three integrator languages, not all of them. Look at what your actual target integrators use, this is usually knowable from your sales/support conversations, not a guess. A polished SDK in the two languages that matter beats a mediocre auto generated stub in twelve. Each SDK should handle: auth header construction, retries with backoff on 429/5xx, webhook signature verification helpers (tie back to Lesson 8), and typed/structured errors.
Wire the changelog into the same pipeline as ship, not as an afterthought. Every change to the public contract, new field, deprecated endpoint, changed default, new required scope, gets a changelog entry as part of the PR that makes the change, not written up later from memory. Tag entries as breaking or non breaking explicitly; this is the raw material Lesson 10's deprecation lifecycle runs on.
Close the loop: route support tickets back into docs/sandbox/quickstart gaps. Every support ticket about "how do I." or "why did this fail." is a DX bug report. If three people ask the same question, that's not three tickets, it's one missing sentence in the quickstart or one missing sample data case in the sandbox. Review this monthly at minimum.

Produce the artifact.

Produce a Developer Experience Audit for your public API, a single page you'd hand to a new hire or a stakeholder to answer "is our platform actually usable by strangers?" Use this table shape:

Fill in "Current state" honestly (even "doesn't exist" is a valid, useful entry), estimate "TTFC impact" as High/Medium/Low based on how many current support tickets trace back to that gap, and leave "Next action" as a single concrete next step, not a project plan. The value of this artifact is that it forces you to look at DX as a system with gaps, rather than a vague sense that "the docs could be better."

Pitfalls.
Writing reference docs before a quickstart exists. Reference docs answer "what does this parameter do" for someone who already knows what they're building. They cannot, by themselves, get a stranger from zero to a working call, that's the quickstart's job, and skipping it means every new integrator has to assemble their own quickstart by reading the entire reference, which most won't do.
Shipping an empty sandbox. An empty sandbox looks done and isn't. It answers none of the questions a developer actually has ("what does a real response look like," "what happens at the edge cases") and just relocates the discovery process to production, which is exactly what a sandbox exists to prevent.
Auto generating SDKs for every language and calling it done. A codegen SDK in a language nobody on your integrator base actually uses is a maintenance cost with zero DX benefit, and a codegen SDK even in the right language, with no hand tuned ergonomics (retry logic, idiomatic naming, helper methods), often barely beats calling the raw HTTP API, so it doesn't move TTFC much either. Prioritize depth in your top languages over breadth across all of them.
Reference docs that drift from the real API. The moment a docs page says something the API doesn't actually do (or vice versa), you've spent an integrator's trust, and trust, once spent, means they now verify everything you say against a live call, which is slower for them and generates more support load for you than accurate docs would have.
A changelog that's really a marketing feed. If your changelog is full of "excited to announce" language and buries the actual breaking change in paragraph three, integrators will stop reading it, and then it can't do its job. Lead with what changed and whether it's breaking; save the enthusiasm for elsewhere.
Treating support tickets as one offs instead of DX signal. If you're not routing repeated support questions back into a doc fix or a sandbox fix, you're paying the support cost of the same gap over and over instead of paying the (usually cheaper) one time cost of closing it.
Optimizing TTFC for the easy path only. A quickstart and sandbox that make the happy path fast, while error handling, rate limits (Lesson 7), and webhook verification (Lesson 8) are only documented in dense reference prose, just delays the pain to the first time something goes wrong in the integrator's code, which is also the moment they're most likely to blame your API and open a ticket instead of reading further.

Terms used.
Developer experience (DX), everything around the API itself (docs, sandbox, SDKs, tooling) that determines how easily someone can successfully use it.
Time to first call (TTFC), the elapsed time from a developer starting to integrate to their first successful real API call; the primary metric for DX quality.
Sandbox, a separate environment, backed by test credentials, where API calls have no real world consequences.
Seeded sandbox, a sandbox pre populated with realistic sample data, including edge cases, rather than starting empty.
SDK (client library, software development kit), a language specific wrapper around the raw HTTP API that handles auth, serialization, retries, and error handling for the caller.
Quickstart, a short, single path, copy pasteable guide aimed at producing one real success as fast as possible, distinct from exhaustive reference docs.
Reference docs, the complete, structural description of every endpoint, parameter, and behavior, best generated from a machine readable API definition (e.g., OpenAPI/Swagger).
Changelog, a dated, versioned public record of what changed in the API, explicitly marking breaking vs. non breaking changes.
OpenAPI spec (Swagger), a machine readable description of an HTTP API's endpoints and shapes, usable to generate both docs and, sometimes, SDKs.

Going deeper.
Read your own quickstart cold, on a machine with none of your team's tooling pre installed, with a stopwatch, this single exercise surfaces more real DX gaps than any amount of internal review, because you stop being able to skip the steps you "just know."
Look at your last month of support tickets and bucket them by which DX layer (sandbox, quickstart, reference docs, SDK, changelog) would have prevented each one, if any. This turns "DX feels weak" into a prioritized, evidence backed list.
This lesson hands off directly to Lesson 10 (Versioning & the Long Game): the changelog you build here is the mechanism the deprecation lifecycle depends on, a version can't be safely deprecated if integrators never reliably hear about it.
Revisit Lesson 8 (Webhooks Out) when building your SDK's webhook helpers, signature verification is exactly the kind of "correct but fiddly" logic that belongs in the SDK, not left to every integrator to reimplement from a docs paragraph.

Check yourself.
Why does an empty sandbox fail to do the job of a sandbox, even though it's technically a safe, consequence free environment?
What's the difference in purpose between a quickstart and reference docs, why do you need both instead of just a very good reference doc?
Why should reference docs be generated from a machine readable spec (like OpenAPI) rather than hand written and maintained separately?
A support ticket says "I called your API and got an empty array, I don't know if that means I did something wrong or if there's just no data." Which DX layer's failure does this most likely trace back to, and what's the fix?
Why is time to first call a better thing to optimize for than "docs completeness"?

Answers
A sandbox's job isn't just safety, it's teaching the shape of the API, realistic responses, pagination, edge cases like errors or empty states. An empty sandbox is safe but teaches nothing, so the developer ends up doing that discovery in production instead, which is the exact risk the sandbox was supposed to remove.
A quickstart gets a stranger to one real success as fast as possible by picking a single opinionated path and hiding everything else; reference docs describe every option exhaustively for someone who already knows roughly what they're doing. A perfect reference doc still fails a brand new developer because it presents everything at once with no path through it, that's a different job than the quickstart does.
Hand maintained docs drift from the real API the moment someone changes behavior and forgets (or doesn't have time) to update a separate docs page. Generating docs from the same spec that defines the API means a docs update is forced to happen whenever the API definition changes, so the two can't silently diverge.
This is a seeded sandbox gap (or, if it's happening in production, a docs gap about what an empty result actually means). The fix is either seeding the sandbox with data so the developer sees a real, non empty response while testing, and/or documenting explicitly what an empty array does and doesn't mean.
"Docs completeness" is easy to inflate (more pages, more words) without actually helping anyone get started, and it doesn't tell you whether developers are succeeding. TTFC is an outcome metric, it directly measures whether the thing you actually care about (developers succeeding quickly) is happening, and it's measurable, so you can tell whether a given DX investment actually helped.

TL;DR.
Developer experience (DX) is the product wrapped around your public API, sandbox, SDKs, reference docs, quickstart, changelog, and for a platform, DX effectively is the product.
Time to first call (TTFC) is the number to optimize: minutes from "found your docs" to "got a real successful response." Instrument it before trying to improve it.
A sandbox must be seeded with realistic sample data, including edge cases, an empty sandbox teaches nothing and just relocates discovery into production.
Quickstarts and reference docs solve different problems: quickstart = one fast path to a first success; reference docs = exhaustive, precise contract for someone who already knows what they want.
Generate reference docs from a machine readable spec (e.g., OpenAPI) so they can't silently drift from the real API.
Build SDKs deep for your top two or three integrator languages rather than shallow across every language, a hand tuned SDK bakes in correct retry, auth, and webhook verification behavior for free.
The changelog is what lets integrators trust you enough to build against you at all, and it's the direct input to Lesson 10's versioning and deprecation lifecycle.
Treat every recurring support ticket as a DX bug report: route it back into whichever layer (sandbox, quickstart, docs, SDK) failed to prevent it.


Part 14. Versioning And The Long Game.

Versioning & the Long Game.
A public API is a promise with a decade long payment plan, versioning policy and deprecation lifecycle are how you keep the promise without going bankrupt.

Tier: 10/10 Versioning & the Long Game Lesson handle:

Intuition.

Every other lesson in this guide taught you how to build a good door into your system: a clean contract, credentials, scopes, rate limits, webhooks, docs. This lesson is about what happens after strangers walk through that door and start living in the house.

Internal code has one property that makes change easy: you can find every caller. Grep the monorepo, see every call site, change the signature, fix the callers, ship. A public API destroys that property on purpose, the whole point of tier 1's "one way door" was to let strangers integrate without asking permission. That means you can never again see every caller. Some integrator wired your API into a script four years ago, the person who wrote it left the company, and it still runs every night at 3am pulling data your business depends on them trusting.

Versioning and deprecation are the discipline of changing a system you can't fully see the users of, without breaking the ones you can't see. It's not a technical problem first, it's a governance problem. The technical mechanisms (a version header, a sunset date, a changelog entry) are cheap. The hard part is deciding, as an organization, what you owe the people who built on you, and holding that line for years after the engineer who made the promise has moved to a different team.

This is the architect level rung of the ladder because the audience shifts. Tiers 3 9 taught individual mechanisms an integrator interacts with directly. This tier is aimed at the platform owner deciding policy: what counts as a breaking change, how long a deprecated version stays alive, who gets told and how, and how much of the org's future roadmap gets mortgaged to old commitments.

What's actually happening.

A version is a compatibility promise, not a release label. Internally, "version 2.3.1 of the billing service" might just mean "whatever's currently deployed." Externally, "API v2" means "this shape, these fields, these semantics, until we tell you otherwise, with enough notice to migrate." The number is a contract boundary, not a changelog entry.

Breaking vs. non breaking is a strict definitional line, not a judgment call. You need a written rule your whole team applies the same way, or engineers will each draw the line differently and integrators will get bitten by "safe" changes that weren't. A reasonable baseline, adapted to your API's actual shape:

Non breaking (ship anytime, same version):
Adding a new optional field to a response
Adding a new endpoint
Adding a new optional request parameter with a sensible default
Adding a new enum value if and only if you've told integrators up front that enums may grow (many teams don't, and get burned)
Loosening a validation rule (accepting something that used to 400)

Breaking (requires a new version):
Removing or renaming a field
Changing a field's type or semantic meaning (a status field that used to be a string becoming an object)
Changing a field from optional to required in a request
Changing default behavior
Tightening validation (something that used to succeed now fails)
Changing error codes or status codes for existing conditions
Changing pagination behavior, sort order, or anything an integrator could be silently depending on

That last bullet is where teams get burned. Sort order that was never contractually promised but has been stable for two years is, in practice, part of the contract, Hyrum's Law: with enough users, every observable behavior of your system will be depended on by somebody, regardless of what you promised.
Common misconception: "We didn't promise that in the docs, so changing it isn't breaking." What you document is what you promise; what integrators observe is what they build against. If a field has been present and non null for two years, some integrator has code that assumes it. Undocumented!= safe to change.

A versioning scheme is a mechanism, and there are really only three that matter. Don't invent a fourth.
URI versioning. Highly visible, cache friendly, trivial for integrators to see what they're pinned to. Downside: implies whole resource tree versions bump together, which encourages big bang version jumps.
Header versioning ( or ). Keeps URIs stable, allows finer grained or date based versioning. Downside: invisible in browser bars and easy to forget, integrators who don't set the header get some default, and that default becomes a silent trap.
Media type versioning. Most "correct" from a REST purist standpoint, least used in practice because it's unfamiliar to integrators and painful to test with a browser or curl one liner.

Whichever you pick, the important design decision isn't the mechanism, it's the granularity. Do you version the whole API as one number (simple to reason about, forces you to bundle unrelated changes together and support N whole API versions), or version individual resources/endpoints (flexible, but now you have a compatibility matrix instead of a single number, and integrators have to track which endpoint is on which version). Most platforms start with whole API versioning because it's easier to communicate, and only split it once the pain of bundling becomes real.

Date based versioning deserves a specific mention because it solves a real problem the integer scheme doesn't: it lets you ship a breaking change to new integrators immediately while existing integrators stay pinned to the version they first integrated against, without you ever having to formally "cut v3." Each account gets a default version pinned to their signup date; anyone can opt into a newer date via the header. This trades a single global deprecation clock for a rolling one, you still eventually retire old dates, just with more of them in flight at once.

Deprecation is a lifecycle, not an announcement. "We're deprecating v1" is not a plan, it's a wish. The plan has stages, each with an owner and an exit criterion:

A version is never just "on" or "off", it moves through announced, warned, and enforced states, each needing its own comms and its own metrics.

The stage that gets skipped most often is "SunsetWarning", actively going and finding the accounts still calling the deprecated version and telling them specifically, not just posting a changelog entry nobody reads. Your access logs already have the answer to "who is still on v1", use it. A changelog post is necessary but not sufficient; a targeted email to the 40 accounts still sending requests, sent to the account owner, is what actually moves migration.

The backward compatibility commitment is a business decision disguised as an engineering one. How long do you support a deprecated version? There's no universally correct number, it's a tradeoff between integrator trust (long windows = you're safe to build on us) and engineering cost (every supported version is code paths, test suites, and on call surface you maintain forever). What matters is that the commitment is written down and honored, not that it's any particular length. A short, reliably honored window builds more trust than a long window you blow through under pressure. The worst position is publishing "12 months" and quietly extending v1 support because a large customer complained, now every integrator on every version has learned your dates are theater, and future deprecations get ignored until you actually break them.

Never ship a breaking change silently, even to fix a bug. If existing behavior was wrong but integrators are relying on it, fixing it is a breaking change from their point of view, and it goes through the same version bump process as any other breaking change, no matter how much you want to just patch it in place because "it was always a bug."

The workflow (copy this).
Write the compatibility contract before you need it. One page, public, linked from your docs: what counts as breaking, what doesn't, minimum notice period before a breaking change ships, minimum support window for a deprecated version, where deprecation notices get posted. Do this before your first breaking change, not during the scramble of your first breaking change.
Pick a versioning scheme and a granularity, and default to whole API + header or URI versioning unless you have a specific reason not to. Simpler schemes are easier for both your team and integrators to reason about; only add granularity once bundling actually hurts.
When a breaking change is needed, design the new version, then design the compatibility shim. Can you translate old version requests into new version logic at the edge, so you maintain one implementation with a translation layer instead of two full parallel implementations? This is usually the highest leverage engineering investment in this whole lesson, it turns "N supported versions" from "N codebases" into "N thin adapters."
Ship the new version alongside the old one, never a hard cutover. Both must be live and correct at the same time for the entire deprecation window.
Announce the deprecation with a concrete sunset date, in the changelog, in the docs, and via direct outreach to active callers of the old version. "Deprecated" with no date is not deprecated, it's a note nobody plans around.
Instrument usage of the deprecated version so you can see the decline curve, and so you know, near the sunset date, exactly which accounts still haven't migrated.
Warn again, individually, as the sunset date nears, not just once at announcement time. A second and third touch, closer to the deadline, is what converts stragglers.
On sunset day, retire the old version (reject its requests with a clear error pointing at the new version and the migration guide, don't just 404 it into confusion) and remove the shim/old code path once you've confirmed zero traffic for a safety window.
Retrospect on the deprecation, how long did the long tail actually take, did the sunset date need to move, what would make the next one smoother, and feed that back into the written contract in step 1.

Produce the artifact.

Write your API's versioning and deprecation policy as a real document you'd publish. Fill in every bracket with an actual decision, not a placeholder, if you don't know yet, that's the thing to resolve first.

Pitfalls.
Treating "deprecated" as an announcement instead of a tracked, enforced lifecycle. If nobody is instrumenting who's still calling the old version, "deprecated" quietly becomes "deprecated forever," and you're now supporting three versions indefinitely.
No written definition of breaking change, so each engineer decides case by case whether their change needs a version bump, and integrators get broken by things your own team called "not breaking."
Bundling unrelated changes into one version bump because the versioning granularity is too coarse, forcing integrators who only cared about one small change to re test their entire integration.
Skipping the compatibility shim and maintaining full parallel implementations of every supported version, which makes each version linearly more expensive to keep alive and creates pressure to sunset early out of engineering fatigue rather than integrator readiness, which then damages trust in your stated support windows.
Announcing a sunset date and then moving it under pressure from one big customer, without moving it for everyone. This is individually reasonable and collectively corrosive: every other integrator now knows dates are negotiable if you complain loudly enough, and stops taking your migration deadlines seriously.
No direct outreach, only a changelog post. Nobody reads changelogs proactively; they read them when something breaks. Your access logs know exactly which accounts are still on the old version, use that list.
Silently "fixing" a bug that integrators depend on, reasoning that since it was never correct, fixing it isn't breaking. From the integrator's side, behavior is behavior, documented or not.
Underestimating the support burden of each additional live version. Every supported version is a codebase (or at minimum a shim) that needs security patches, that shows up in every incident's scope, and that new engineers need to learn before they can safely touch the platform. This is the direct, ongoing cost of the "one way door" from tier 1, the door doesn't just stay open, someone has to keep paying rent on every room behind it.
No sandbox on the new version before it becomes current (tier 9), so integrators can't start migrating until the version is already live in production, compressing their real migration window even though your calendar window looks generous.

Terms used.
Breaking change, any change that could cause a correctly written existing integration to behave incorrectly or fail. Defined by policy, not by intent.
Version, a named, frozen compatibility contract for the API surface (or a slice of it), not a build or release label.
Deprecation, the state between "still fully supported" and "retired," during which a version keeps working but carries a published end date.
Sunset date, the date a deprecated version stops being served.
Compatibility shim, a translation layer that lets old version requests be served by new version logic, avoiding a full parallel implementation.
Hyrum's Law, with enough users of an API, every observable behavior of the system (documented or not) will end up depended on by someone.
Support window, the minimum published duration a version is guaranteed to remain live after being deprecated.
Long tail, the small, slow to move set of integrations still on a deprecated version as the sunset date approaches, usually the ones that determine how painful the retirement actually is.

Going deeper.
Search "Stripe API versioning" and "Stripe API changelog" to see a date based versioning scheme running in production for years, including how they handle per account version pinning.
Search "Hyrum's Law" for the original formulation, it reframes almost every pitfall in this lesson as a single underlying force.
Read your own API's access logs, filtered by version header/path, for the oldest version you currently support. If you can't easily answer "which accounts are still on this version," that's the first gap to close, before writing any policy document, build the query that answers it.
Compare your drafted breaking vs non breaking list against a real production incident (yours or a postmortem you can find) where a "non breaking" change broke someone, it usually reveals a category the list didn't cover.

Check yourself.
Why is Hyrum's Law a stronger argument for what you must treat as a compatibility promise than your own API documentation is?
A teammate wants to skip the "sunset warning" outreach step because "we already posted it in the changelog three months ago." What's wrong with relying on that alone?
What's the actual engineering payoff of building a compatibility shim between two versions instead of maintaining two full parallel implementations?
Your team ships a bug fix that changes a response field from always present to sometimes null. Under the definitions in this lesson, is that breaking? Why does it matter that the change fixed a real bug?
Why does moving a published sunset date for one large complaining customer damage trust with integrators who never asked for an extension?

Answers
Documentation states intent; Hyrum's Law says usage creates obligation regardless of intent. With enough integrators, any stable observable behavior, documented or not, becomes something someone's code depends on, so the real contract is "everything integrators can currently observe," not "everything we wrote down."
A changelog is read reactively, when something already broke, not proactively, months before a deadline. Without direct outreach to accounts still showing traffic on the deprecated version, you have no signal on who's actually at risk and no lever to move stragglers before the sunset date arrives.
It converts "N versions supported" from "N codebases to maintain, patch, and reason about in every incident" into "one current implementation plus N thin translation layers," which is dramatically cheaper to keep correct and secure over the multi year lifespan a public API commitment implies.
Yes, it's breaking. Whether the old behavior was a bug is irrelevant to whether integrators built against it; if code depended on the field always being present, this change can crash or corrupt their integration. It ships as a new version with notice, not a silent patch, regardless of the underlying motivation being a legitimate fix.
Every other integrator learns, by observation, that published dates are negotiable under enough pressure. That destroys the value of the entire policy, integrators stop planning migrations around your stated deadlines and instead wait until something actually breaks, which is precisely the behavior a written, honored policy exists to prevent.

TL;DR.
A version is a compatibility promise you're committing to hold for years, not a release label.
Write down, in advance, exactly what counts as a breaking change, undocumented but stable behavior counts too (Hyrum's Law).
Pick one versioning mechanism (URI, header, or media type) and one granularity (whole API is the sane default); don't invent more schemes than you need.
Deprecation is a multi stage lifecycle, current, deprecated, sunset warning, retired, not a single announcement.
Instrument who's still calling old versions; a changelog post alone doesn't move the long tail, direct outreach does.
Build compatibility shims instead of maintaining full parallel implementations per version wherever you can.
Never move a published sunset date for one customer without moving it for everyone, inconsistency destroys trust in every future date you publish.
Never ship a breaking change silently, even as a "bug fix", if integrators depend on the behavior, changing it is breaking.
Every supported version is ongoing engineering cost: security patches, incident scope, and onboarding burden for new engineers, for as long as it stays alive.
The written, honored policy is the actual product here, the version number and sunset header are just its enforcement mechanism.


Part 15. Debug.

Customer Facing Integrations: Debugging at Staff Level.
Diagnosing a public API when the reporter is a stranger you can't call back, the bug is in code you don't control, and every fix is a promise you can't take back.

Debugging a public API is unlike debugging your own product in one decisive way: you are missing half the system. The integrator's code is a black box, they describe symptoms in their own vocabulary, they've often already worked around the problem in a way that hides it, and you can never sit down at their keyboard. So staff level debugging here is less about stepping through a stack trace and more about reconstructing the other half of the wire from the shadow it casts on your telemetry, and knowing which shadows lie. This doc assumes you've built the panel in Tools; here we drive it.

How this layer fails.

The characteristic failures of a public API surface are not the generic bugs of any web service. They cluster into a handful of shapes specific to having invisible customers on a contract you published:
Contract drift breaks. The server started returning a subtly different shape, a field went nullable, a number became a string, an enum gained a value, an error moved from 400 to 422, and every integration that hard coded the old assumption broke at once, silently, on your deploy. Nobody chose to make a breaking change; the change was breaking and nobody noticed (dictionary: breaking change).
Auth and scope failures. A key is revoked, expired, or rotated on the integrator's side but still cached on yours (or vice versa); a token is missing a scope after you renamed or split one; a client secret leaked and got auto revoked out from under a live integration. These present as sudden 401/403 walls on previously working calls.
Rate limit and quota surprises. An integrator's traffic grew, or their retry loop went pathological, and they hit a 429 they don't understand, often because they have no visibility into their own consumption. Or worse: one integrator's for loop degrades everyone because your per key fairness has a hole.
Webhook delivery failures. Events that never arrive, arrive twice, arrive out of order, arrive at a stale URL, or fail signature verification because the integrator computed the HMAC over the wrong bytes. The outbound half fails in ways the inbound half never does, because you are now the flaky client.
Version skew bugs. Two integrators on two pinned versions experience the same endpoint differently; a bug fix on the current version is a "regression" to someone who depended on the old behavior. The bug report is version relative and the reporter never mentions their version.
Environment confusion failures. Test keys hitting live endpoints or live keys hitting the sandbox; a call that "works in the sandbox but 404s in prod" because the integrator's data only exists in one. The prefix (sk test vs sk live ) exists precisely because this failure is so common.
Idempotency and retry damage. A non idempotent operation retried after a timeout, or an at least once webhook processed twice, producing duplicate charges/orders/records, a data integrity bug that surfaces days later as "why are there two of everything."

Notice how many of these are not bugs in your code at all, they're mismatches between what you promised, what you changed, and what a stranger assumed. That's the domain's signature.

The triage sequence, the first fifteen minutes.

Order matters because each step is cheaper than the next and disqualifies whole branches of the search. Work it top to bottom:
Attribute the report to one integrator, one credential, one version. Before anything else, turn "the API is broken" into "app id X, key id Y, api version v1, endpoint." Everything downstream depends on this. If your telemetry can't do this, you have a tooling gap, not a debugging problem, stop and fix the panel. Why first: an unattributed report is unfalsifiable; a scoped one is halfway solved.
Read the 4xx vs 5xx split for that integrator. This single cut decides which half of the system you're debugging. A spike in 5xx is yours, a deploy, a dependency, your logic. A wall of 4xx is usually theirs, malformed requests, missing scope, wrong version, expired key, and your job shifts from "fix the bug" to "why did their correct yesterday requests become wrong today, and is that our contract's fault?" Why second: it's the cheapest possible test and it picks the direction you walk for the next ten minutes.
Check "what changed on our side" against the report's start time. Cross reference the onset against your deploy log, config changes, and, critically, any change to the public spec, scopes, or limits. Most integration breaks are your change meeting their assumption. Why third: if a deploy lines up with the onset, you've likely found it, and rollback becomes the fastest fix (see below).
Reproduce in the sandbox with a test credential. Run the reported call yourself on neutral ground. If it reproduces, it's in your logic/contract; if it doesn't, the fault is environment or data specific to them, which redirects the whole investigation. Why fourth: reproduction converts a secondhand symptom into a firsthand fact, and a surprising fraction of reports don't reproduce, which is itself the answer.
Only now, pull individual request traces. With the integrator, version, error class, timing, and reproducibility known, read the actual request/response pairs. Why last: traces are high detail and low context; reading them before the cheap cuts means drowning in specifics without a hypothesis.

The discipline is to never skip the cheap steps for the exciting one. Junior instinct jumps to reading raw traces; the staff move is to spend the first two minutes narrowing so the traces you eventually read are the right three.

Localizing the fault, cutting the search space in half.

Every good bisection here exploits a boundary the public API domain hands you for free:
The 4xx/5xx line is your first and best bisection: it splits "our fault" from "their fault" in one read. Half the system gone in ten seconds.
The your side / their side line via the webhook delivery log. For any outbound problem, a logged 2xx puts the fault on their side of the wire, a logged 5xx/timeout on the delivery path, and no attempt on the subscription. Three way split from one record.
The reproduces in sandbox line. Reproducible becomes logic or contract; not reproducible becomes environment, data, or their client. This cleaves the "is it even our code" question cleanly.
The version line. If one pinned version misbehaves and another doesn't, the fault is in the delta between them, go straight to the spec diff and changelog for those two versions rather than the whole codebase.
The one integrator / all integrators line. Query whether the symptom is isolated to one app id or spread across many. One app points at their config, their data, their traffic shape; many apps at the same moment points at your change. This is the fastest way to tell "their bug" from "our incident."
The credential age line. For auth failures, bisect on when the credential was issued or rotated. A 401 wall that starts exactly at a rotation grace window expiry is a rotation propagation bug, not a logic bug, the timing localizes it before you read a line of auth code.

The unifying idea: you rarely need to bisect your code. You bisect the space of explanations, us vs them, this version vs that, one caller vs all, and the domain gives you a clean cut for each.

The hard bugs.

These are the ones that eat afternoons. Each has a signature and a way a staff engineer corners it.

1. The silent contract drift break. A deploy loosened a field to nullable or an ORM change reordered a serialization, and integrations that assumed the old shape break, but your tests pass because your tests use your own assumptions. The nightmare is that it's invisible on your side: your 200s look healthy, the breakage lives entirely in their parsers. Corner it: diff the OpenAPI spec across the suspect deploy and look for any field that changed type, nullability, or presence. Contract tests (dictionary: API contract) that encode a real consumer's expectations are the permanent fix, they fail your build when you'd have broken theirs.

2. The rotation propagation heisenbug. A key is revoked or rotated and mostly stops working, but some requests still succeed because a node has the old validity cached, or some still fail because a node hasn't seen the new key yet. It's intermittent, correlated with which server handled the request, and impossible to reproduce on demand. Corner it: stop trying to reproduce and instead instrument the validation path, log which key state each node saw and when. The bug is almost always a cache without a fast invalidation story. The tell is that failures cluster by server or by a TTL boundary, not by request content.

3. The duplicate processing timebomb. An at least once webhook or a retried non idempotent write ran twice, and the damage, a double charge, a duplicate order, surfaces days later as a data integrity complaint with no obvious trigger. By then the logs may have rolled. Corner it: work backward from the duplicated records to their creation timestamps and correlate with your delivery/retry log for a redelivery or a client retry in that window. The permanent fix is upstream: idempotency keys (dictionary) so the second execution is a no op. If you're debugging this reactively, you already lost, this is a design bug wearing a debugging costume.

4. The prod only, one integrator ghost. Reproduces for exactly one integrator, only in production, never in your sandbox. Maddening because your instinct says "our code is deterministic, this is impossible." It isn't impossible, it's their data or their environment: a Unicode name that breaks your serializer, a request volume that trips a limit, a legacy record only they still have. Corner it: get the exact failing request from your logs (not their retelling), then replay that byte for byte against the sandbox. The difference between "works" and the real failure is the entire bug, and it's almost always a specific data value you didn't imagine.

5. The version relative "regression." You fix a bug; an integrator who depended on the buggy behavior reports the fix as a break. Both of you are right, which is why it's hard, there's no clean "correct" to converge on. Corner it: confirm the reporter's pinned version, then decide it as a policy question, not a code one: was the old behavior part of the contract or an accident they leaned on? The answer routes to your deprecation lifecycle (Versioning & the Long Game), not to a hotfix.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
"They're getting 401s, so our auth is broken." Usually it's a rotated/expired credential on their side, or a scope you renamed, not a bug in your auth code. Check credential state and recent scope changes before you touch the auth path.
"The 429s mean we're under provisioned." A 429 is a contract, not a capacity signal (dictionary: rate limit, 429). The integrator hitting it is being correctly told to slow down. The real question is whether their traffic grew or their retry loop went pathological, often the 429s are a symptom of their broken backoff, and raising the limit just moves the wall.
"They never got the webhook, so our delivery is broken." The delivery log frequently shows a logged 2xx, you delivered, they ACKed and lost it. Chasing your event pipeline here is chasing a phantom; the fault is past your boundary.
"It's intermittent, so it's a race in our code." In this domain "intermittent" more often means cache propagation (rotation, revocation) or which pinned version / which node handled it, an attribution gap, not a concurrency bug. Attribute before you assume a race.
"It works in the sandbox, so our code is fine, must be their infra." Sometimes true, but "works in sandbox, fails in prod" is just as often a data difference (a value only prod has) or an environment mismatch (test key on live endpoint). Don't exonerate your logic until you've replayed the real prod request.
"Many integrators broke at once, must be an outage." Sometimes it's a deploy that shipped a breaking contract change. An "outage" you can't find in your infra metrics but that lines up perfectly with a release is a contract break, not a downtime event.

When to stop debugging.

A public API raises the stakes on the mitigate vs root cause decision, because every minute of breakage is breakage across many integrators you can't warn individually, and because the reporters can't be looped into your investigation. Stop root causing and stabilize when:
Many integrators are affected and the onset lines up with a recent deploy. Roll back first, understand later. The blast radius of a public contract break is your whole ecosystem; the cost of a rollback is one revert. This is the clearest rollback first case in the domain, don't finish the investigation on a live wound.
A credential has leaked. Revoke first, forensics second (see Tools). The leaked key compounds damage every minute it stays valid; root causing how it leaked is a calmer conversation once it's dead.
One integrator is degrading the others. Contain them at the gateway (tighten their bucket, or temporarily throttle the offending app) to protect the many, then work out why your fairness enforcement let them through.

How to stabilize without destroying the evidence, because a public API incident will get a postmortem and possibly an integrator facing writeup:
Before you roll back, capture the fingerprint of "bad": the spec diff, a sample of failing requests with their app id/version, the error code distribution, and the deploy SHA. A rollback erases the live symptom; if you didn't snapshot it, you can't prove root cause afterward.
Prefer additive mitigations to destructive ones. Re widening a limit, re adding a removed field, or flipping a feature flag off preserves the broken state's history better than a hard rollback and is often reversible in seconds.
Log the mitigation itself as a deliberate event, so the postmortem timeline distinguishes "the bug" from "our response to the bug." Confusing the two is how postmortems reach wrong conclusions.

The staff judgment: your job in the moment is the integrator ecosystem's stability, not your curiosity. Root cause is owed to the postmortem, not to the incident. Stabilize the many, preserve the evidence, and do the real diagnosis when nothing is on fire.

See also.
Tools, the instrument panel this playbook drives
The route up (concepts), the 10 rung ladder these failures map onto
Secret Rotation, the credential lifecycle detail behind the rotation heisenbug
Versioning & the Long Game, how version relative "regressions" get resolved as policy
Rate Limiting & Quotas, the fairness model behind the 429 false trail
Webhooks, delivery, retry, and signing depth for the outbound failures
Incident Response, the mitigate first, preserve evidence discipline in general


Part 16. Tools.

Customer Facing Integrations: Tools.
The staff engineer's instrument panel for running a public API as a product, the tools that let you see what strangers are doing to your surface, and fix it before they open a ticket.

Everything in the concepts ladder is about the design of a platform surface. This doc is about the instruments you run it with. The difference between a senior engineer and a staff engineer on a public API is rarely the design, it's that the staff engineer can answer, in ninety seconds, "which app, which key, which scope, which version, which endpoint, and is it us or them?" That answer only exists if you built the panel before you needed it. The recurring theme below: your integrators are invisible, you can never call them back, and so your tooling is the only way you ever learn what they're experiencing.

The toolbox at a glance.

Core tools, deeply.

The API gateway (the edge).

What it is. The layer every public request passes through before it reaches your application code: it authenticates the credential, resolves it to an integrator identity, enforces scopes, applies rate limits and quotas, routes by version, and emits the first per caller telemetry that exists anywhere in your system.

How a staff engineer actually uses it. Not as "the thing that returns 401s." The gateway is where you make identity a first class dimension of every request. The tutorial usage is "add auth middleware." The staff usage is: the gateway stamps every request, before it fans out to any service, with a resolved app id, key id, granted scopes, and api version, and propagates those as context so every downstream log line and metric can be sliced by them. When an integrator reports a problem, you don't grep application logs hoping the API key happens to be in there; you already have a per app view because the edge attributed it at the door. The gateway is also where you enforce the fairness promise from Limits & Quotas: per app and per key buckets so one stranger's for loop can't starve the rest.

Power move. Route the version at the edge and record it as a dimension, not deep in a controller. When you can answer "what fraction of traffic on is still asking for the v1 shape, broken down by app" as a dashboard query, deprecation stops being archaeology and becomes a countdown you can actually manage.

Blind spot. The gateway sees the request and the response envelope, status, latency, credential, size, but not why your business logic produced a 422, and nothing at all about what the integrator's own code did with the response. It cannot tell you that they parsed your ISO timestamp wrong or that their retry loop is disabled. It sees the door, never the room.

Per credential observability.

What it is. Structured logs and metrics where the primary keys you can filter and group by are app id, key id, scope, api version, and endpoint, not just host and path. This is the single highest leverage tool in the whole domain.

How a staff engineer actually uses it. The invisible customer problem (Rung 1: "a product whose customers you'll never meet and can never call back") means your telemetry is your only feedback channel. So you build it to answer integrator shaped questions, not infra shaped ones. Infra observability asks "is the box healthy?" Platform observability asks "is this integrator's experience healthy?" A staff engineer keeps a saved view: error rate, p95 latency, 429 rate, and 4xx vs 5xx split, all grouped by app. That split is diagnostic gold, a spike in 5xx is your fault; a spike in 4xx is usually their code sending malformed requests, and the fix is a better error message and docs, not a rollback.

Power move. Give every error a stable, machine readable error code (a short string like an enum, distinct from the HTTP status), log it, and chart the top codes per app. Integrators paste those codes into support tickets, your docs can deep link to them, and you can spot "forty apps suddenly hitting scope insufficient" the instant it starts, which is how you catch a botched scope change before the tickets arrive.

Blind spot. It shows you your side of the wire perfectly and their side not at all. A perfectly delivered 200 that their client then dropped on the floor looks identical to a healthy call. You are always inferring the integrator's experience from the shadow it casts on your logs.

The OpenAPI spec as the source of truth.

What it is. A single machine readable description of the public surface, resources, fields, types, status codes, error shapes, that is authoritative, not decorative. Reference docs, SDKs, request validation, and contract tests all generate from or check against it.

How a staff engineer actually uses it. The failure this prevents is drift: the docs say one thing, the SDK does another, the server does a third, and each of your invisible customers built against whichever one they happened to read. A staff engineer makes the spec the upstream artifact, the server validates against it, the docs render from it, the SDKs generate from it, so the three can't silently disagree. The spec is also the diff surface for change review: you can mechanically compare "spec before" to "spec after" and see every field that moved, which is the raw input to the breaking vs non breaking judgment from Versioning & the Long Game.

Power move. Diff the spec in CI on every PR and require a human to acknowledge any removal or type narrowing. A removed field or a loosened to tightened validation is a breaking change (dictionary: breaking change) whether or not the author noticed, surfacing it automatically turns "oops we broke everyone" into a reviewed decision.

Blind spot. The spec describes shape, not behavior. It cannot express "this field is null until the order ships," "these two params are mutually exclusive," or "results are eventually consistent for a few seconds." Those semantic promises live in prose and in your integrators' assumptions, and they break in ways no schema diff will ever catch.

The webhook delivery log.

What it is. A per integrator record of every outbound event you tried to deliver: the event, the target URL, each attempt, the HTTP status the integrator's endpoint returned, and the redelivery state. It is the observability tool for the outbound half of the platform (Webhooks Out).

How a staff engineer actually uses it. Webhooks invert the normal debugging direction, you are the client and the integrator's server is the flaky dependency. When they say "we never got the order.created event," the delivery log is the arbiter: either you have a record of a 2xx (their problem, they ACKed and lost it) or you have 5xx/timeouts (a delivery problem you can retry) or no attempt at all (a subscription/config problem). A staff engineer treats the delivery log as the evidence that ends the "did you send it / no you didn't" standoff, because your commitment is at least once delivery (dictionary) and the log is proof of whether you met it.

Power move. Expose the delivery log and a manual redelivery button to the integrator in the portal. Most "missing webhook" tickets evaporate when the integrator can see the attempt, see their own endpoint returned a 500, and replay it themselves once they've fixed their side, no ticket, no context switch for you.

Blind spot. A 2xx from their endpoint means they received and acknowledged the event, not that they processed it correctly. They can ACK and then crash. The log proves delivery, never handling, which is exactly why the contract asks them to be idempotent rather than asking you to guarantee their processing.

Secret scanning and the revocation path.

What it is. The detection plus response pair: external scanning (partner programs that recognize your key format in public repos and notify you) and internal scanning (your own logs, tickets, and error tracker), wired to a revocation action that can kill a specific credential in seconds. Grounded in Secret Rotation.

How a staff engineer actually uses it. The premise is "assume every key leaks." So the tool isn't the scanner alone, it's the closed loop: detect a leaked key, revoke it fast, notify the owner, and offer a clean re issue. A staff engineer measures the loop by its slowest link, which is almost never detection and almost always propagation, a revocation that takes twenty minutes to clear a cache is a broken feature dressed as a working one.

Power move. Give keys a stable, recognizable prefix and register it with the external scanning partner program before you have real keys in the wild. The prefix is what lets a scanner recognize your secret at all; registering early means the day a customer commits their, you find out in minutes instead of never.

Blind spot. Scanning catches keys that surface in places it can see, public code, your own logs. It is blind to the leak that matters most: a key sitting in a private breach, a stolen laptop, or a compromised CI provider. Detection is a safety net with real holes, which is why rotation and least privilege exist alongside it rather than instead of it.

The sandbox and version usage analytics (the quieter two).

Sandbox. An isolated environment with seed data and test keys where nothing has real world consequences. Beyond onboarding, its staff use is reproduction: it's the neutral ground where you and the integrator can run the same call and compare, without anyone risking production data. If you can't reproduce a report in the sandbox, that itself is a strong signal the fault is environment specific (their prod data, their network) rather than in your logic.

Version usage analytics. The dashboard that answers "who is still on the thing I want to delete." This is the tool that converts the "every endpoint is a promise you can't take back" problem from a fear into a plan: you can't responsibly announce a Sunset date until you can see the exact set of apps still calling the old version and watch that number trend toward zero as you nudge them off.

Choosing under pressure.

Which instrument you reach for first depends entirely on the shape of the report. The common ones:
"Your API is broken / we're getting errors." Go to per credential observability first, filtered to their app id. Read the 4xx vs 5xx split before anything else: 5xx means look inward (your logic, a deploy, a dependency); a wall of 4xx means look at their requests (malformed input, missing scope, wrong version) and your error messages. This ten second split tells you which direction to even walk. Only then pull individual request traces.
"We never received the webhook." Go straight to the webhook delivery log for their subscription. The record decides it: a logged 2xx ends the conversation on their side; 5xx/timeout is a retry story; no attempt is a subscription/config story. Don't debug your event pipeline until the log tells you an event was actually generated and sent.
"A key leaked" (or scanning fired). Revocation path first, forensics second. Kill the exposed credential now, confirm propagation, notify the owner, offer re issue, then use per credential logs to assess whether it was used maliciously in the window it was live. Stabilize before you investigate; the leaked key is compounding damage every minute it stays valid.
"One integrator is degrading everyone." Go to the gateway's per key metering. Confirm it's a single caller problem (one app dominating the buckets) versus a systemic one, then lean on the per app rate limit that should already be containing them. If it isn't contained, that's a gap in your fairness enforcement, not a capacity problem, see Rate Limiting & Quotas.

The meta move: let the report's shape pick the tool, and always read the cheap diagnostic (the error class split, the delivery record) before the expensive one (individual traces).

Setup that pays rent.

The staff move in this domain is almost entirely front loaded, because your customers are invisible and one way: the incident is never the time to add attribution, because the incident is precisely when you can't. Instrument these before you have a single external caller:
Attribute every request at the edge. Resolve and stamp app id, key id, granted scopes, and api version at the gateway and propagate them as context into every downstream log and metric. This one decision is what makes the entire panel sliceable by integrator. Retrofitting it after launch means a spelunking expedition through logs that never carried the identity in the first place.
Give errors a stable machine readable taxonomy. A short error code per failure mode, separate from the HTTP status, logged and charted. Integrators quote it in tickets; you catch class wide regressions the moment they start.
Register your key prefix with external secret scanning before issuing real keys. The prefix and the partner registration are what turn "a customer leaked a key" from an unbounded exposure into a minutes long one. There is no way to do this retroactively for keys already in the wild.
Build the webhook delivery log, with redelivery, from day one. Retrofitting delivery history means you have no evidence for the first wave of "we never got it" tickets, which is exactly when you most need it.
Make the OpenAPI spec authoritative and diff it in CI. If the spec is generated from hand written docs instead of being the upstream source, drift is already baked in. Wire the spec diff into review so breaking changes are surfaced mechanically, not spotted by luck.
Stand up per version, per endpoint usage analytics before your first deprecation, not during it. "Who still calls v1" must be a query, not a research project, otherwise you'll never feel safe naming a Sunset date, and your old versions will live forever.
Support and log idempotency keys. Both your inbound write endpoints and your outbound at least once webhooks depend on integrators being able to safely retry; if you can't see idempotency keys in your logs, you can't debug the duplicate processing reports that will come.

Each of these is cheap to add before launch and enormously expensive to add after, because after launch you're adding it blind, on a live surface, for callers you can't coordinate with. Build the panel first; then the incidents become boring.

See also.
Debugging at Staff Level, the playbook that drives these instruments
The route up (concepts), the 10 rung ladder these tools serve
Rate Limiting & Quotas, the fairness enforcement behind the gateway
Webhooks, the delivery, retry, and signing depth behind the outbound log
Contract Testing, catching breaking changes before they ship


Part 17. Dictionary.

Customer Facing Integrations, Dictionary.

429 Too Many Requests, the HTTP status code an API returns when a caller has exceeded its rate limit or quota. It should come with a header telling the caller when it's safe to try again.

access token, the credential an OAuth flow ultimately hands to an app, presented on each API call to prove the app has been authorized to act on a user's behalf. It's typically short lived and scoped to whatever permissions the user granted.

API contract, the documented, implicit promise an API makes to its callers: request/response shapes, status codes, error formats, and behavior. Breaking the contract without warning breaks every integration built against it, which is why versioning and deprecation policy exist.

API key, a single opaque credential (usually a long random string) that identifies and authenticates a calling application or account. Simpler than OAuth, no user consent flow, so it's typically used for server to server integrations rather than acting on behalf of an end user.

API reference docs, the exhaustive, generated or hand written listing of every endpoint, parameter, field, and error code an API exposes. Distinct from a quickstart: reference docs are for looking something up, not for learning the API end to end.

at least once delivery, the delivery guarantee most webhook systems offer: an event will be delivered one or more times, never zero, but duplicates are possible (retries after a timeout, network blips). Consumers must handle duplicates themselves, usually via idempotency keys.

authorization code flow, the standard OAuth 2.0 flow for server side apps: the user is redirected to the provider to log in and consent, the provider redirects back with a short lived authorization code, and the app exchanges that code (plus its client secret) for an access token. Safer than handing tokens directly through the browser because the secret exchange happens server to server.

backward compatibility, the property that new versions of an API don't break existing callers, old requests still work, old response fields are still present. The thing a versioning and deprecation policy exists to protect.

bearer token, an access token that grants access to whoever "bears" (holds) it, with no additional proof of identity required on each request. Simple but means the token itself is the entire security boundary, if it leaks, it's usable until revoked or expired.

breaking change, any API change that could break an existing integration written against the old behavior: removing a field, renaming an endpoint, tightening validation, changing a status code. The trigger for bumping a major version and starting a deprecation clock.

changelog, the running, human readable record of what changed in the API release over release, new endpoints, deprecations, bug fixes, breaking changes. The first thing an integrator checks when something that used to work stops working.

client ID, the public identifier assigned to a registered OAuth app, sent openly as part of the authorization flow. Safe to expose (it's not a secret), it's how the provider knows which app is asking for access.

client secret, the private credential paired with a client ID, used by an OAuth app to authenticate itself when exchanging an authorization code for a token. Must never be exposed in client side code or a mobile app binary, leaking it lets anyone impersonate the app.

consent screen, the page a provider shows the end user during OAuth authorization, listing exactly what the requesting app wants access to (the scopes) and asking the user to approve or deny. The trust moment of delegated authorization, vague or overly broad consent screens erode user trust.

credential lifecycle, the full arc a credential (API key, secret, token) goes through: issuance, rotation, expiry, and revocation. A platform needs a story for every stage, not just issuance, most incidents happen at rotation or revocation, when the old credential should have stopped working and didn't.

cursor pagination, a pagination strategy where each response includes an opaque cursor pointing to the next page, instead of page numbers or offsets. More robust than offset pagination when the underlying data set changes between requests, it won't skip or duplicate rows.

deprecation policy, the platform's public commitment to how much notice it gives before removing or changing an API feature, and for how long old versions keep working. The thing that lets integrators trust the platform enough to build on it at all.

developer experience (DX), how easy and pleasant it is for an outside developer to go from "I want to integrate" to "it works in production", docs quality, error message clarity, SDK ergonomics, sandbox availability. Good DX is a direct driver of platform adoption.

developer portal, the self serve web property where integrators register apps, generate API keys, manage OAuth credentials, read docs, and view their own usage/quota. The front door to the platform product.

hashed key storage, storing only a one way hash of an API key server side (never the plaintext), the same pattern used for passwords. Means a database breach doesn't hand out usable live keys, the platform can only verify a presented key against the hash, not recover it.

HMAC signature, a cryptographic signature attached to a webhook payload, computed from the payload and a shared secret, that lets the receiver verify the request genuinely came from the platform and wasn't tampered with in transit. The standard way to authenticate inbound webhooks since there's no login flow on that side.

idempotency key, a client supplied unique value attached to a request so that if the same request is retried (due to a timeout or at least once delivery), the server can recognize the duplicate and return the original result instead of double processing it. Essential for safely retrying non idempotent operations like payments.

incremental authorization, requesting a minimal set of scopes upfront and asking for additional scopes later only when the user takes an action that needs them, rather than front loading every possible permission at initial consent. Reduces the intimidating wall of permissions problem on the consent screen.

internal API, an API meant only for the platform's own frontend, mobile app, or internal services to consume. Contrasted with a public API: internal APIs can change freely since the platform controls every caller.

key prefix, a short, recognizable string prepended to an API key (e.g. sk live, sk test ) that identifies the key's type at a glance, useful for leaked credential scanning, log redaction, and telling live and test keys apart without decoding anything.

key revocation, immediately and permanently invalidating a credential so it stops working, typically done when a key is known or suspected to be compromised. Distinct from expiry (which is scheduled), revocation is a manual, urgent action.

leaked credential scanning, automated scanning of public places (GitHub repos, paste sites) for accidentally committed API keys, usually paired with the platform proactively revoking any key it finds exposed. A safety net for the inevitable developer who commits a file.

least privilege, the principle that an integration should be granted only the scopes/permissions it actually needs to function, nothing more. Limits the blast radius if that integration's credentials are ever compromised.

live vs test keys, a pair of API keys per account, one that acts on real production data (live) and one that acts against a sandbox with no real world side effects (test). Lets integrators build and debug without risking real customer data or triggering real charges.

OAuth 2.0, the industry standard protocol for delegated authorization: letting a third party app act on a user's behalf without ever seeing the user's password. The backbone of "third party app access" on any platform product.

OAuth app registration, the step where a third party developer registers their app with the platform, providing a name, redirect URI(s), and requested scopes, and receiving a client ID and client secret in return. The prerequisite to running any OAuth flow.

platform product, a product strategy where, beyond the core product, the company exposes a public API and lets outside developers build integrations, apps, or workflows on top of it. Turns the product into an ecosystem, but adds a permanent support and stability burden.

public API, an API intentionally exposed for third party developers outside the company to build against. Unlike an internal API, changes to it must be versioned and communicated because the platform doesn't control who's calling it or how.

quickstart, a short, task oriented doc ("get your first API call working in 5 minutes") aimed at a brand new integrator, as opposed to the exhaustive API reference. The single biggest lever on developer experience, a bad quickstart loses developers before they see the product's value.

quota, a cap on total usage over a longer window (e.g. calls per day, or per billing period), as opposed to a rate limit which caps burst speed. Quotas are often tied to pricing tier.

rate limit, a cap on how many API requests a caller can make in a short window (e.g. per second or per minute), enforced to protect the platform's infrastructure from being overwhelmed by any single caller. Exceeding it returns a 429.

redirect URI, the URL the OAuth provider sends the user back to after they approve or deny consent, carrying the authorization code. Must be pre registered exactly by the app developer, an unregistered or mismatched redirect URI is one of the classic OAuth attack vectors (token/code interception).

refresh token, a longer lived credential issued alongside an access token, used to obtain a new access token once the old one expires, without forcing the user to log in and consent again. Lets short lived access tokens stay short lived (safer) without hurting user experience.

Retry After, the HTTP response header, sent alongside a 429 or 503, telling the caller how long to wait before retrying. Well behaved API clients read and respect it instead of retrying blindly.

sandbox environment, an isolated environment integrators can build and test against that mimics production but has no real world consequences, no real charges, no real emails sent, no real customer data touched. Usually paired with seed data and test keys.

scope, a named unit of permission an OAuth app can request (e.g., ). The building block of least privilege, the user sees and approves scopes individually on the consent screen rather than granting blanket access.

secret rotation, periodically or on demand replacing a credential (API key, client secret) with a new value, typically while briefly supporting both old and new so nothing breaks mid rotation. A basic hygiene practice that limits how long a leaked secret stays useful.

SDK, a software development kit: a client library in a given programming language that wraps the raw HTTP API into idiomatic function calls, handling auth, retries, and serialization for the developer. Reduces integration time dramatically compared to hand rolling HTTP calls, but is itself another surface the platform has to build and maintain per language.

semantic versioning, a versioning convention (MAJOR.MINOR.PATCH) where major version bumps signal breaking changes, minor bumps signal backward compatible additions, and patch bumps signal fixes. Gives integrators a fast, standardized signal for how risky it is to upgrade.

Sunset header, an HTTP response header  that tells a caller the exact date an endpoint or API version will stop working. The machine readable counterpart to a deprecation policy announced in the changelog.

support burden, the ongoing cost of running a public API: answering integrator questions, triaging bug reports from third party code you don't control, and maintaining backward compatibility indefinitely. Often underestimated when a platform strategy is first proposed, it doesn't stop once the API ships, it starts then.

three legged OAuth, informal name for the standard OAuth flow involving three parties: the user, the third party app, and the platform (authorization server). Contrasted with two legged flows (like client credentials) where there's no end user in the loop, just app to platform.

URI vs header versioning, the two common ways to signal API version on a request: baking it into the URL path  versus passing it in a request header. URI versioning is more visible and cache friendly; header versioning keeps URLs stable but is easier for callers to forget to set.

usage plan, a named tier (e.g. free, pro, enterprise) that bundles a specific rate limit and quota together, usually tied to what the integrator is paying. The commercial layer on top of raw rate limiting.

version pinning, an integrator explicitly locking their integration to a specific API version rather than always calling "whatever is current." Protects the integration from breaking changes on newer versions, at the cost of not automatically getting new features, and it's why a deprecation policy has to account for pinned callers who never upgrade voluntarily.

webhook, an outbound HTTP callback the platform sends to a URL the integrator provides, firing automatically when a specific event happens (e.g. "order created"). The inverse of the integrator polling the API, the platform pushes instead. Cross reference: see the Webhooks study guide for delivery, retries, and signing in depth.

webhook subscription, the record of which event types an integrator wants pushed to which URL, configured either via the developer portal or an API call. Determines what triggers a webhook delivery for that integrator.
