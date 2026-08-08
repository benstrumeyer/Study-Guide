# Lesson 7 — Deserialization, Misconfiguration, and Cryptographic Failures

> **Defaults and primitives**: Three classes that quietly devastate systems not because attackers are clever, but because developers reached for the wrong tool or left a dangerous door standing open.

**Tier:** Advanced  ·  **Lesson handle:** A one-page hardening checklist: one deserialization decision (data-only + validated), a misconfiguration sweep of at least six items with safe settings, and a crypto-primitives category table.

---

## Intuition

Picture a flat-pack furniture delivery. You open the box, unfold the instruction sheet, and follow it faithfully: tab A into slot B, screw C into bracket D. The furniture assembles exactly as designed. Now imagine the instruction sheet was substituted somewhere in the postal system. The new sheet looks almost identical, but buried in step 14 it says: "while you're at it, rewire the electrical panel in the room." You follow the instructions. The furniture is fine. Your house is now wired to a timer you did not put there.

That is native object deserialization with untrusted input. The deserializer is the obedient flat-pack assembler: it follows instructions without judgment. The "instructions" — a Java serialized object, a Python pickle, a PHP unserialized blob — are not passive data. They are executable specifications. The deserializer does not ask whether the instructions came from you or from someone who intercepted the package. It builds what it is told to build. And because every class already on the application's classpath or module path is potentially reachable, an attacker who understands the shape of those classes can craft instructions that steer the assembler through a path ending in code execution. That path is called a gadget chain.

Now shift the analogy. Imagine you moved into a new office building. The previous tenant left the master PIN unchanged on the door lock — the factory default — because changing it felt like admin overhead. Left a "stack trace visible" setting turned on in the web server because it helped them debug during setup. Left the storage bucket configured to list all its contents to anyone who asked. These are not design flaws. They are inertia flaws. Nobody made a decision to be insecure; they just never made the decision to be secure. Security misconfiguration is inertia dressed as configuration.

Finally, imagine the building's safe. The lock is a combination lock, but the facilities manager chose a three-digit combination because it was easier to remember, and they wrote it on a sticky note inside the drawer. The safe is real, the idea is correct, but the primitive — the implementation — is catastrophically weak. Cryptographic failures are this: the right concept (protect the secret, hash the password) executed with the wrong tool, wrong key length, wrong algorithm, or no key at all.

All three of these classes — deserialization, misconfiguration, and cryptographic failures — share a theme: they are not about clever attackers finding novel logic flaws. They are about reaching for a dangerous default, an unsafe primitive, or no primitive at all, and then being surprised when someone exploits the resulting gap. The fix is not to out-think the attacker. It is to reach for the right category of tool from the beginning, and to know how to verify which tool that is.

---

## What's actually happening

### 1. Insecure Deserialization

Serialization is the process of turning a live in-memory object graph into a stream of bytes that can be stored or transmitted. Deserialization is the reverse: turning bytes back into live objects. The critical word is "live." When a native serialization format (Java's built-in object serialization, Python's `pickle`, .NET's `BinaryFormatter`, Ruby's `Marshal`, PHP's `unserialize`) reconstitutes an object, it does not just fill in a struct. It executes the object's constructor or lifecycle hooks. It resolves class references against whatever is on the path at that moment. It can, in effect, call code.

A gadget chain exploits this. The attacker does not need to inject a class from outside the application. The application already has hundreds of classes on its classpath — framework internals, logging libraries, ORM components, utility code. Some of those classes, when constructed in the right order with the right field values, form a chain: class A's `readObject` method calls class B's `invoke`, which calls class C's `toString`, which calls `Runtime.exec`. Each step is a "gadget." The chain is assembled by the attacker's crafted serialized blob. The deserializer just follows the instructions.

The practical consequence is that deserializing untrusted data with a native format can produce remote code execution with no other prerequisite. No SQL parser, no browser, no second step. Just: receive bytes, call deserialize, own the server. This is why the remedy is categorical, not surgical. You do not filter the input and use native deserialization anyway. You do not write a blocklist of dangerous class names and hope you caught them all. You stop deserializing untrusted input with native object formats, full stop.

```mermaid
flowchart TD
    A["Attacker crafts serialized blob"] --> B["Deserializer reconstructs objects"]
    B --> C["Class A readObject calls Class B invoke"]
    C --> D["Class B invoke calls Class C toString"]
    D --> E["Class C toString calls Runtime.exec"]
    E --> F["Remote code execution"]
```

*Each class is already on the application's classpath, the attacker only supplies the order and field values.*

The alternative is a data-only format. JSON is the canonical example: it carries strings, numbers, arrays, and maps. It has no concept of "execute this constructor" or "call this lifecycle hook." When you receive untrusted input, you parse it as JSON — or any other data-only format — and you get back a data structure, not a live object. This does not mean you are done. Parsed data is still untrusted. A JSON payload can carry unexpected fields, mistyped values, oversized arrays, or semantically invalid shapes. This is where schema validation comes in: you define the structure you expect and reject anything that does not conform before you act on the values.

The decision tree for any untrusted parse point is: can I use a data-only format here? If yes, do so, then validate the schema. If a legacy system absolutely requires native deserialization, the mitigations become layered and difficult — sandboxing, class allow-lists, integrity signing of serialized blobs — but none of them is as clean or as reliable as not doing it at all.

```mermaid
flowchart TD
    Q1{"Untrusted parse point found"} --> Q2{"Can a data-only format be used?"}
    Q2 -->|Yes| A["Parse as JSON<br/>Apply schema validation"]
    Q2 -->|No, legacy requires native| Q3{"Cryptographic integrity<br/>check on blob?"}
    Q3 -->|Yes, signed and verified| B["Layered mitigation<br/>sandbox + class allow-list"]
    Q3 -->|No| C["Flag HIGH severity<br/>Plan removal"]
```

*Take the data-only branch whenever it exists, the native-format branch is a fallback with weaker guarantees at every step.*

One nuance worth naming: "our own format" does not automatically mean "trusted." Internal microservices can be compromised. Message queues can be poisoned by an attacker who gained partial access earlier. Serialized blobs stored in databases were written by code that may have had a bug. The trust model for deserialization must be "does this blob have a cryptographic integrity guarantee I control?" not "is it ours?" If the answer is no, treat it as untrusted and use a data-only path with validation.

### 2. Security Misconfiguration

Security misconfiguration is unglamorous. It does not have a clever acronym or a striking demo. It is just: someone left a door open. But it is one of the highest-frequency vulnerability categories because it does not require a developer mistake in logic — it requires only a developer who did not take an explicit action to harden a default.

The common forms:

**Default or unchanged credentials.** A database installed with a well-known default username and password. An admin panel whose credentials are in the vendor's public documentation. A cloud service with a shared key that never got rotated after an employee left. Attackers know these defaults. They try them first.

**Verbose error pages in production.** When an unhandled exception reaches the browser with a full stack trace, it hands the attacker a map: the framework version, the file paths, the class names, sometimes the query that failed. This is not a theoretical risk — it makes targeted exploitation faster and more reliable. Development environments legitimately need verbose errors. Production environments need a user-friendly error page and a logging pipeline that captures the details internally.

**Directory listing.** A web server configured to respond to requests for directories without an index file by enumerating the directory's contents. This can expose source files, configuration, backup files, or deployment artifacts that were never meant to be browsable.

**Overly permissive CORS.** CORS is the browser's mechanism for deciding whether a script on one origin can read the response from a request to another origin. The header `Access-Control-Allow-Origin: *` tells the browser "any origin may read this response." On its own, for a purely public API serving no user-specific data, this is fine. The dangerous combination is pairing a wildcard origin with `Access-Control-Allow-Credentials: true`. The spec actually prohibits the browser from sending credentials with a wildcard origin, but misconfigured CORS is often more subtle: a server that echoes back whatever `Origin` header the request sent, effectively granting any site the rights of a trusted origin while looking like a dynamic policy. When credentials are in play, only the specific origins that genuinely need them should be listed explicitly.

**Missing security headers.** Response headers like Content-Security-Policy, X-Frame-Options, and others instruct the browser to enforce protective behaviors. Their absence is not a vulnerability in the classical sense — it does not directly allow an exploit — but it removes a compensating layer that makes several classes of attack easier to land. Omitting them when they would be free to add is a misconfiguration of the "never made the decision" variety.

**Debug mode in production.** Frameworks often have a debug or development mode that enables verbose logging, interactive error pages (sometimes with a console where you can execute code), auto-reloading, and detailed internal state exposure. Deploying with this mode active is a severe misconfiguration that can directly lead to code execution in the worst cases.

**Unpatched or outdated components.** Dependency vulnerabilities are a subcategory of misconfiguration: they arise not from wrong settings but from wrong (stale) component versions. When a library has a known vulnerability and you are running it in production, you are misconfigured in the sense that you have knowingly or unknowingly chosen the unsafe option. Dependency scanning in CI gives you awareness; remediation is a policy and process question.

The connective tissue across all of these is that the fix is a deliberate, auditable sweep — not a one-time event but a repeatable checklist baked into your deployment process. The checklist should be specific enough to have a clear "yes/no" answer for each item. Vague controls ("make sure security is configured well") are not controls; they are intentions.

### 3. Cryptographic Failures

Cryptography is a domain where being almost right is indistinguishable from being completely wrong. A password stored with the wrong hash function is, practically speaking, as insecure as one stored in plaintext — it is just harder to notice until a breach happens. Cryptographic failures collect under three main shapes:

**Wrong storage for passwords.** A password must be stored in a form that lets you verify it later but does not let an attacker who steals the database recover it quickly. Fast general-purpose hash functions fail this test: they are designed to be fast, and hardware can try billions of combinations per second against a leaked hash database. Password hashing requires a deliberate, slow, salted function specifically designed to resist brute force — one that has a tunable work factor you raise over time as hardware improves. The category is well-established; the specific function you should reach for is something you verify in current security guidance for your language and framework, because recommendations evolve. The principle is constant: use the category called "password hashing function," not the category called "fast general-purpose hash."

**Secrets stored insecurely.** An API key hardcoded in source code is in version control. Everyone with access to the repository has it. Everyone who ever had access to the repository, including former employees, probably still has it from a clone. A database password in a `.env` file checked in to git is not materially better. Keys and secrets belong in a secret management system — dedicated infrastructure that provides them to the running application at deploy or runtime without embedding them in the codebase or build artifacts. Secret scanning in CI catches mistakes before they are committed; it does not substitute for never putting them there in the first place.

**Weak algorithms or predictable randomness.** Some algorithms that were considered acceptable at some point in computing history are now known to be broken or weak against modern attacks. The specific list of which algorithms are now considered unsafe is something you verify in current authoritative guidance — not something to memorize as a fixed fact, because the frontier moves. The principle is: for any crypto operation, look up the current recommendation for your language's ecosystem and use that. Do not invent your own scheme. Do not reach for the most familiar function name without checking whether it is the right one for the job.

Predictable randomness is a separate failure that looks like cryptography but is not: generating tokens, session identifiers, or keys using a random number generator that is not cryptographically secure. Ordinary random number generators are designed for statistical distribution — they make reasonable dice, not unpredictable secrets. A cryptographically secure pseudo-random number generator (CSPRNG) is what you use for anything security-sensitive. In every major language runtime there is an established API for this. Use it by default. Do not reach for the convenience random function for anything that needs to be a secret.

**Reversible or plaintext storage.** Encrypting data symmetrically with a key you control is reversible — given the key, you can get the original back. That property is appropriate for data you need to retrieve in its original form (credit card numbers stored for future charges, for example). It is not appropriate for passwords, because you never need to retrieve the original password — you only need to verify that the user knows it. Using reversible storage for passwords means that a breach of the database plus a breach of the key gives the attacker everyone's passwords. The categories are not interchangeable: use password hashing for passwords, use encryption for data-you-need-back, use secret management for the keys.

```mermaid
flowchart TD
    D{"What are you protecting?"}
    D -->|"Password, never need original back"| P["Password hashing function<br/>(slow, salted, tunable work factor)"]
    D -->|"Data you need to retrieve later"| E["Symmetric encryption<br/>(key you control)"]
    D -->|"Key or credential itself"| S["Secret management system"]
    D -->|"Token, session id, reset code"| R["CSPRNG"]
```

*Picking encryption for a password is the same category mistake as picking a fast hash, the fix is choosing the right box, not a better version of the wrong box.*

### The connective tissue

What unites these three classes is that they are all failures of defaults and primitives rather than failures of novel logic. You avoid insecure deserialization not by out-thinking the gadget chain, but by refusing to use the native deserializer on untrusted input. You avoid cryptographic failures not by understanding the full mathematics of every algorithm, but by knowing which category of tool to reach for and verifying the current specific recommendation in the docs. You avoid misconfiguration not by anticipating every possible attacker, but by running a deliberate, repeatable sweep of your config surface before and after every deployment.

This also means that the skill this lesson develops is partly epistemic: know what you do not know. Specific algorithm names, header values, library defaults — these change. Security guidance gets updated. What does not change is the category structure: use a data-only format for untrusted input; use a password hashing function for passwords; use a CSPRNG for tokens; use a secret store for keys; sweep the config surface on every deploy. When you need the specific parameter, you go to the current authoritative source for your ecosystem. You do not rely on memory. This is not hedging — it is the correct mental model for a fast-moving domain.

---

## The workflow (copy this)

1. **Find every untrusted-data parse point in the codebase.** Search for calls to native deserialization APIs — language-specific terms like the Java `ObjectInputStream`, Python `pickle.loads`, PHP `unserialize`, .NET `BinaryFormatter.Deserialize`, Ruby `Marshal.load`. For each one: is the input untrusted (does it come from outside the trust boundary)? If yes, the answer is almost always to replace it with a data-only parse plus schema validation, not to add filters around a dangerous deserializer.

2. **For any native deserialization that cannot be removed immediately**, document the data source and treat it as a high-severity finding. Verify whether the blob has a cryptographic integrity check that you control — signed by a key only your system holds, verified before deserialization. If not, it is unprotected. Put removal of native deserialization on the roadmap as a structural fix, not a permanent compensating-control story.

3. **Run a config sweep.** Work through the following checklist item by item against the actual deployed configuration, not the theoretical one. Default and changed credentials — check every service, not just the application itself. Error verbosity — confirm production returns generic errors to the browser and logs detail internally. Directory listing — off. CORS — list every `Access-Control-Allow-Origin` header in use; verify no wildcard is paired with credentials. Security headers — verify presence and configuration against current guidance for your framework. Debug/development mode flags — off in all production and staging environments. Dependency versions — run a dependency scanner and triage findings.

4. **Audit crypto choices against category-correct primitives.** For every password storage call, verify it is using the password-hashing category, not a general-purpose hash. For every token or session identifier generation, verify it uses the platform's CSPRNG API. For every stored secret (keys, credentials), verify it comes from a secret management system, not source code or unencrypted config. For every encrypted data store, verify the algorithm in use is the current recommended one for your ecosystem — do not rely on the default if you do not know what the default is.

5. **Verify specifics against current docs.** Do not treat memory as authoritative for algorithm names, header values, or library defaults. For each crypto choice, the framework's current security documentation or a current authoritative guidance source is the reference. This is a deliberate step in the workflow, not an afterthought.

6. **Write the checklist as a living document.** The artifact from this lesson is not a one-time audit. It is a checklist your team runs on every significant deployment. Add CI gates where possible: dependency scanning runs on every pull request; secret scanning blocks commits with credentials; config validation checks fire in the deploy pipeline. Automate what can be automated so the sweep is not optional.

---

## Produce the artifact

```
=== HARDENING CHECKLIST — Rung 7 ===

--- PART 1: DESERIALIZATION DECISION ---

For each parse point in the codebase:

[ ] Parse point identified: ______________________
    Data source: ______________________
    Format currently used: ______________________

Decision:
[ ] Using a data-only format (JSON or equivalent)?
      If YES:
      [ ] Schema validation applied before any use of parsed values?
      [ ] Parsed values treated as untrusted after parsing?

[ ] Using native object deserialization?
      If YES (requires explicit justification):
      [ ] Data source documented: ______________________
      [ ] Cryptographic integrity check on blob (signed, key controlled by us)?
            [ ] YES — describe: ______________________
            [ ] NO — flagged as HIGH severity, on roadmap for removal: ______________________
      [ ] Class/type allow-list applied (defense-in-depth only, not primary mitigation)?

Verdict: [ ] Safe (data-only + validated)   [ ] Needs remediation

--- PART 2: MISCONFIGURATION SWEEP ---

Run against the ACTUAL deployed config, not docs or defaults assumed.

[ ] Default / changed credentials
      Every service with a login surface:
      [ ] Credentials changed from factory/vendor default
      [ ] Credentials not present in source code or unencrypted config
      [ ] Credentials rotated after any team member departure

[ ] Error verbosity
      [ ] Production returns generic, user-friendly error pages to browser
      [ ] Full stack traces / internal paths / query text logged internally only
      [ ] Staging treated the same as production for this control

[ ] Directory listing
      [ ] Disabled on all web server / storage configurations
      [ ] No browseable paths to source, config, or artifact files

[ ] CORS configuration
      [ ] List every Access-Control-Allow-Origin value in use: ______________________
      [ ] No wildcard (*) paired with Access-Control-Allow-Credentials: true
      [ ] No server that echoes back the request Origin header without an explicit allow-list
      [ ] Credentialed CORS restricted to the minimum required specific origins

[ ] Security headers
      [ ] Current recommended headers verified against framework guidance
          (do not rely on memory for the full list — check current docs)
      [ ] Presence confirmed in production HTTP responses (not just config)

[ ] Debug / development mode
      [ ] All debug / dev flags confirmed OFF in production
      [ ] All debug / dev flags confirmed OFF in staging
      [ ] Interactive error consoles / auto-reload disabled

[ ] Dependency / component versions
      [ ] Dependency scanner run against current lock file
      [ ] Critical / high findings triaged
      [ ] Remediation plan in place for unresolved findings
      [ ] Scanner integrated into CI (runs on every PR)

--- PART 3: CRYPTO PRIMITIVES CATEGORY TABLE ---

For each use case, verify the correct category is in use, then verify the
specific tool against current docs for your ecosystem — do not rely on memory.

Use Case               | Category Required                | Current impl | Verified against docs?
-----------------------|----------------------------------|--------------|----------------------
Password storage       | Deliberately slow, salted        |              | [ ] YES  [ ] NO
                       | password-hashing function with   |              |
                       | tunable work factor              |              |
-----------------------|----------------------------------|--------------|----------------------
Session token / CSRF   | Output of platform CSPRNG,       |              | [ ] YES  [ ] NO
token / reset token    | sufficient bit length            |              |
generation             |                                  |              |
-----------------------|----------------------------------|--------------|----------------------
Application secrets /  | Secret management system         |              | [ ] YES  [ ] NO
API keys / DB creds    | (not source code, not env file   |              |
                       | in repo, not build artifact)     |              |
-----------------------|----------------------------------|--------------|----------------------
Data encryption        | Current recommended symmetric    |              | [ ] YES  [ ] NO
(data you need back)   | algorithm per ecosystem docs;    |              |
                       | key from secret management       |              |
-----------------------|----------------------------------|--------------|----------------------
Data integrity /       | Current recommended MAC or       |              | [ ] YES  [ ] NO
signing                | signing scheme per ecosystem     |              |
                       | docs; key from secret management |              |

Notes on "Verified against docs?":
- For each NO: add a task to look up current recommendation and update.
- Do not substitute memory for this check. Recommendations evolve.

=== END CHECKLIST ===
```

---

## Pitfalls

**Pitfall 1: Deserializing untrusted input "because it's our own format"**
The tell: a code comment or PR description says "this is fine, it's internal" or "this is our own format" as the justification for using a native deserializer on bytes that cross a network boundary.
Fix: The question is not who produced the bytes in the happy path — it is who could produce the bytes if they gained any access to the channel. Internal message queues, stored blobs, and API bodies from other services can all be tampered with. Treat any native deserialization of data you did not produce in the same process in the same request as untrusted. If you need the data to be trustworthy, add a cryptographic integrity check you control, or switch to a data-only format.

**Pitfall 2: Leaving debug mode or verbose errors in production**
The tell: an exception in production returns a response body containing a stack trace, file path, framework version string, or database error message. Often introduced when a developer enables verbose errors for a debugging session and the config change is never reverted before deployment.
Fix: Make error verbosity an explicit, required, environment-specific config value — one that defaults to off rather than on. Verify it in the deployment checklist, not just the code review. Log full detail internally; surface only a reference ID to the browser.

**Pitfall 3: Credentialed wildcard CORS**
The tell: the server sends both `Access-Control-Allow-Origin: *` and `Access-Control-Allow-Credentials: true`, or it echoes back the request's `Origin` header without filtering it against an explicit allow-list, while also allowing credentials. The second form is more common and harder to spot — it looks like a thoughtful dynamic policy but is functionally equivalent to granting every origin full credentials access.
Fix: Enumerate the specific origins that legitimately need credentialed cross-origin access. Configure an explicit allow-list of those origins and reflect only those. Wildcard is only appropriate for public, uncredentialed responses. Audit every CORS configuration against this principle, not just the most obvious one.

**Pitfall 4: Using a fast hash for passwords**
The tell: password storage uses a general-purpose hash function. This is recognizable in code review by the function name — if it is not specifically in the password-hashing category (slow, salted, work-factor-tunable), it is wrong for this use case.
Fix: Migrate to the password-hashing category. Existing stored hashes cannot be retroactively upgraded without users re-authenticating, so plan a migration: re-hash on next login, expire or force-reset accounts that never log in. The migration path is well-understood; the urgency is high if a breach ever occurs.

**Pitfall 5: Hardcoded keys and weak randomness for tokens**
The tell: a grep for common credential patterns in source history finds API keys, database passwords, or signing keys committed directly. Or: session tokens or password reset tokens are generated with the language's standard (non-cryptographic) random function, making them statistically predictable to an attacker who observes a large enough sample.
Fix: Remove hardcoded secrets immediately — rotate the key, revoke the old one, move to a secret management system. For token generation, always use the platform's CSPRNG API. Treat this as a default: CSPRNG unless you explicitly need statistical distribution and explicitly confirm there is no security implication.

**Pitfall 6: Trusting an outdated dependency**
The tell: a dependency scanner reports known vulnerabilities against a library version in the lock file, and the finding is triaged as "low priority" because the vulnerable code path is thought to be unreachable, or because upgrading has a large diff.
Fix: The "unreachable" judgment is hard to make reliably and even harder to keep correct as the codebase evolves. A dependency with a known critical vulnerability is a time-limited risk exposure: the finding is public, exploit tooling is often public, and the fix is usually a version bump. Establish a policy for remediation timelines by severity and automate the scanner in CI so findings do not age silently.

---

## Terms used

- **Insecure deserialization** — Deserializing untrusted bytes with a native object format, which can enable remote code execution via gadget chains. The deserializer follows the instructions encoded in the bytes without distinguishing attacker-crafted from legitimate objects.

- **Gadget chain** — A sequence of classes already present on the application's path that, when a crafted serialized object is deserialized, chains method calls into code execution. The attacker assembles the chain from the victim application's own dependencies.

- **Remote code execution (RCE)** — An attacker causing arbitrary code to run on the server. A possible outcome of insecure deserialization; one of the highest-severity exploit outcomes.

- **Data-only format** — A serialization format (e.g. JSON) that produces plain data rather than live objects, avoiding the code-execution risk of native deserialization. Still requires schema validation to be safe.

- **Schema validation** — Verifying parsed data conforms to an expected structure and types before use. Pairs with data-only formats to make deserialization safe by catching unexpected shapes and values.

- **Security misconfiguration** — Vulnerabilities from insecure settings: default credentials, verbose errors, directory listing, permissive CORS, debug mode in production, unpatched components. Caused by inertia and omission rather than logic errors.

- **CORS** — Cross-Origin Resource Sharing; browser rules governing which origins may read cross-origin responses. Misconfiguration — particularly credentialed wildcard origins — is a common and impactful security flaw.

- **Security headers** — Response headers that instruct browsers to enforce protective behavior. Missing them is a common misconfiguration that removes compensating layers at no cost to add.

- **Cryptographic failure** — Mishandling of secrets or cryptographic primitives: plaintext or reversible storage of passwords, fast hashing of passwords, hardcoded keys, weak or legacy algorithms, or predictable randomness.

- **Password hashing function** — A deliberately slow, salted function category designed for storing passwords, as opposed to fast general-purpose hashes which are unsafe for this use. Has a tunable work factor raised over time as hardware improves.

- **Salt** — Random data combined with a password before hashing so identical passwords produce different hashes and precomputed-hash (rainbow table) attacks fail. A property of correct password-hashing functions, not something you add manually.

- **Work factor** — A tunable cost parameter of a password-hashing function that deliberately slows hashing to resist brute force. Raised over time as hardware improves and the original tuning becomes fast enough to be attacked.

- **Secret management** — Storing credentials and keys in a managed secret store rather than in source or config, so hardcoded secrets become a deploy-time failure rather than a permanent historical exposure.

- **CSPRNG** — Cryptographically secure pseudo-random number generator. The category of randomness required for tokens, keys, and other security-sensitive values. Distinct from statistical random number generators, which are not designed to produce unpredictable output.

- **Dependency scanning** — Automated checking of third-party components for known vulnerabilities, typically run in CI. Gives awareness of the exposure; remediation is a separate policy and process question.

---

## Going deeper

**Read:**
- The current OWASP guidance on each of these three classes (Insecure Deserialization, Security Misconfiguration, Cryptographic Failures) at owasp.org is the authoritative starting point. Read the specific section for the language and framework ecosystem you work in, verifying current algorithm and library recommendations rather than assuming this lesson's qualitative framing is the last word.
- Your framework's security hardening guide. Most mature frameworks have a dedicated production hardening checklist covering headers, debug settings, and CORS. This is more actionable than generic guidance.
- Your platform or cloud provider's secret management documentation. Understanding how secrets are injected at runtime versus baked into images is a practical prerequisite for removing hardcoded credentials.

**Practice:**
- Run a config sweep on one service you own right now, using the checklist from this lesson as the template. For each item where the answer is "I don't know," find the authoritative source for your stack and get to a definite yes or no. Document the results.
- Search the codebase for native deserialization APIs by name. For each hit, trace the data source. Decide whether the input is trusted by definition or could conceivably be tampered with. Write a one-line comment on each one explaining the trust model.
- Run your dependency scanner and look at the findings you have been deferring. For the top-severity ones, check whether the vulnerable code path is actually reachable — not by intuition, but by tracing from a request entry point.

**Bridge to Rung 8 — Reading a Diff Like an Attacker:**
You now have a working vocabulary for all the major vulnerability classes: injection, XSS, broken access control, SSRF, insecure deserialization, misconfiguration, and cryptographic failures. Rung 8 fuses them into a single reviewing skill. Instead of studying each class in isolation, you will learn to read a code change — a pull request, a diff — and trace every untrusted input from where it enters to where it lands, asking at each step whether one of these classes could be exploited. The discipline of naming the class, the exploit, and the fix — precisely and actionably — is what separates a useful security review comment from a vague concern. Everything you have built through Rung 7 is the vocabulary. Rung 8 is the sentence.
