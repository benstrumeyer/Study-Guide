# Admin Panels & Internal Tools — Dictionary

**access log** — a record of who viewed or fetched what, and when. Narrower than an action log: it captures reads, not just writes, and is often the only trail that shows a support agent *looked at* a customer's data even if they never changed anything.

**access review** — a periodic (often quarterly) check of who has standing access to what, done by a manager or security team to catch accounts that should have been deprovisioned or scoped down. Usually the control that actually finds stale god-mode access, since nobody remembers to revoke it in real time.

**act-as** — a mode where a staff member performs actions as if they were the subject (submitting forms, clicking buttons, changing settings) rather than just viewing the subject's screen. Riskier than view-as because it produces real side effects under someone else's identity, so it needs stronger consent, logging, and time-boxing.

**action log** — a record of privileged actions taken (refund issued, password reset, entitlement changed), as opposed to an access log of things merely viewed. The core evidence trail for "who did what to whom."

**actor** — the staff member (or service) actually performing a privileged action. Distinguished from the "subject" so every audit entry can answer both "who did this" and "to whom was it done."

**admin panel** — a web UI, usually separate from the main product, that lets internal staff view and modify data or configuration the ordinary end-user UI doesn't expose. The most common shape of "internal tool."

**allow-list** — an explicit list of the only things permitted (IP ranges that can reach the admin panel, actions a role may perform, tables a connection may query), with everything else denied by default. Preferred over a deny-list because a deny-list requires you to anticipate every bad thing in advance.

**append-only log** — a log that can only be written to, never edited or deleted in place; corrections are new entries, not overwrites. A prerequisite for a trustworthy audit trail — if old entries can be silently changed, the log can't be relied on as evidence.

**approval workflow** — a process where a privileged action or access grant must be requested and then approved by a second person before it takes effect. Turns a single actor's judgment into a two-person decision, and is how break-glass and just-in-time access requests are usually gated.

**audit trail** — the complete, chronological record of privileged actions and (often) accesses, tied to actor, subject, timestamp, and reason, kept in a form that's hard to alter after the fact. The thing you produce when a customer, regulator, or lawyer asks "prove what happened to my account."

**authorization** — the check that decides whether an already-identified actor is *allowed* to do a specific thing (as opposed to authentication, which just confirms who they are). RBAC, least privilege, and object-level authorization are all mechanisms for making this decision.

**back office** — the broader category of internal-facing systems and processes (of which admin panels are the UI layer) that run the business but aren't customer-facing — order management, billing operations, content moderation queues, and so on.

**blast radius** — how much damage a single compromised credential, bug, or bad click in an internal tool can cause — how many customers, how much data, how reversible. The central risk metric for judging whether a tool is over-privileged.

**break-glass access** — emergency access that bypasses normal approval, granted under the assumption that the situation (outage, security incident) is more urgent than the process, but that triggers heavy logging and mandatory after-the-fact review. Named for breaking the glass on a fire alarm — you're allowed to do it, but everyone will know you did.

**confirmation gate** — a deliberate extra step (a "type the customer's email to confirm," a modal with a scary warning) placed in front of a destructive or high-blast-radius action to prevent accidental clicks. Cheap, high-value friction.

**consent** — the customer's (or subject's) agreement to being impersonated, viewed, or acted-on-behalf-of, ideally captured explicitly (a support ticket, an in-app prompt) rather than assumed from a support request alone.

**data masking** — showing a modified, non-real version of sensitive data in the UI (e.g., a card number as `**** 1234`) so staff can still work with the record's shape without seeing the real value. Different from redaction: masking usually still lets the field be matched or partially verified.

**data source connection** — the credential and connection a low-code admin tool (Retool, Forest Admin) uses to reach the production database or API. A major blast-radius lever in its own right: whatever scope this connection has, every screen built on the tool inherits.

**deprovisioning** — removing a person's or service's access when it's no longer needed (role change, offboarding, project end). The step most often skipped, which is why access reviews exist.

**drift** — the gap that opens up between what a system's configuration/entitlements/permissions *should* be and what they actually are, from manual overrides accumulating without being cleaned up or reconciled.

**dual control** — a requirement that two people, acting independently, must both take part in a sensitive action (one initiates, one confirms) before it executes. A specific mechanism for achieving separation of duties.

**entitlement** — what a customer account is actually allowed to use — a plan tier, a feature limit, a seat count — as recorded in the system, which support tools can grant or override.

**environment separation** — keeping production, staging, and development as genuinely distinct systems with distinct credentials and data, so an admin tool pointed at staging can never accidentally touch real customer data (and vice versa).

**feature flag** — a runtime toggle that turns a feature on or off (or for a subset of accounts) without a code deploy. Admin panels commonly expose feature flags as one of the overrides support staff can flip.

**Forest Admin** — a low-code admin-panel platform that generates a back office UI from an existing database schema, similar in category to Retool. Named here as a build-vs-buy reference point, not evaluated in depth.

**god-mode** — informal term for a tool or account whose permissions are unscoped and unaudited — it can do essentially anything to any customer's data with no gate in between. The failure mode every other term in this dictionary exists to prevent.

**idempotency** — a property of an action where doing it more than once has the same effect as doing it once (e.g., "set entitlement to Pro" vs. "grant one more month of Pro"). Important for support actions because retries, double-clicks, and replayed requests are common, and a non-idempotent refund or reset can cause real damage if it fires twice.

**IDOR (insecure direct object reference)** — a vulnerability where an ID in a URL or API call (like a record ID) can be swapped to access another user's record, because the system checks that you're logged in but not that you're allowed to see *that specific* record. The classic bug object-level authorization is meant to prevent.

**impersonation** — a support/admin capability that lets staff operate the product as a specific customer would see or use it, for diagnosis or hands-on help. The umbrella term for view-as and act-as; the brief's central concern is making this safe (audited, consented, scoped, time-boxed) rather than god-mode.

**insider threat** — the risk that a legitimate, authorized staff member misuses their access — out of malice, coercion, or carelessness — as opposed to an external attacker. The reason audit trails and separation of duties exist even for trusted employees.

**internal tool** — any software built for a company's own staff to operate the business, rather than for end customers — admin panels, support consoles, and back-office systems are all internal tools.

**just-in-time access** — access that is granted only when actually needed, for a limited duration, rather than held permanently. The opposite of standing access, and a core mitigation for blast radius.

**least privilege** — the principle that every actor should have the minimum access required to do their job, no more. The organizing principle behind RBAC, scope, and object-level authorization.

**low-code platform** — a tool (Retool, Forest Admin, and similar) that lets teams build internal UIs by wiring up data sources and pre-built components instead of writing a full custom application. The "buy" side of the build-vs-buy decision for admin panels.

**maker-checker** — another name for dual control: one person (the maker) proposes or performs an action, a different person (the checker) reviews or approves it, so no single individual's action goes unchecked.

**multi-factor authentication (MFA)** — requiring a second proof of identity beyond a password (an app code, a hardware key) to log in. Table stakes for any internal tool with privileged access, since a leaked password alone shouldn't be enough to reach god-mode.

**named identity** — logging in as yourself, under your own individually-attributable account, rather than through a shared login. What makes an audit trail meaningful — you can't attribute an action to "the support team," only to a person.

**need-to-know** — a narrower cousin of least privilege specifically about information: staff should only be able to *see* the data relevant to the task in front of them, not browse everything just because their role technically permits it.

**object-level authorization** — checking not just "is this user allowed to call this API" but "is this user allowed to act on this specific record." The check whose absence causes IDOR bugs.

**on-behalf-of** — a pattern where an actor performs an action that is recorded and treated as being done for a subject's benefit (e.g., an agent submits a form on-behalf-of a customer who called in), distinct from impersonation in that the actor may act in their own UI rather than inhabiting the customer's view.

**override** — a manual change that supersedes a system's normal, automated state (extending an expired trial, force-setting an entitlement, bypassing a validation rule). Powerful and necessary for support, but the primary source of drift if not tracked and reconciled.

**password reset** — a support action that lets staff trigger or force a reset of a customer's login credentials. One of the more sensitive "support actions" in the brief, since it's also a classic social-engineering target — an attacker who can talk a support agent into a reset gets account takeover.

**PII (personally identifiable information)** — data that can identify a specific individual — name, email, SSN, address, and so on. The category of data that data masking, redaction, and need-to-know exist to protect inside internal tools.

**privilege escalation** — gaining more access than originally granted, either through a bug (a role check that's missing somewhere) or through legitimate-looking steps that combine into more power than intended (e.g., an override that quietly grants standing access instead of a one-time change).

**privileged action** — any action available only to internal staff, not ordinary users, because of the power or risk it carries — refunds, resets, entitlement overrides, impersonation. The category of thing that needs auditing, gating, and least-privilege scoping.

**provisioning** — granting a person or service the access/accounts they need when they start a role or a project. The counterpart to deprovisioning.

**rate limit** — a cap on how many times an action can be performed in a given window, applied to internal tools to blunt the damage of a compromised or malicious account doing something repeatedly and fast (e.g., a script issuing hundreds of refunds).

**RBAC (role-based access control)** — assigning permissions to roles (e.g., "support agent," "billing admin") rather than to individuals directly, then assigning people to roles. The standard mechanism for implementing least privilege at scale.

**read replica** — a copy of the production database kept in sync for read-only queries, often what a data-browsing internal tool is pointed at instead of the live primary database, so heavy or exploratory admin queries can't slow down or lock the real system.

**read-only mode** — a mode or a whole tool restricted to viewing data with no ability to modify it. A cheap way to grant visibility (satisfying "need to look something up") without creating a blast radius.

**reason-for-access** — a short justification a staff member is required to enter before viewing sensitive data or taking a privileged action, captured alongside the action in the audit trail. Doesn't prevent misuse by itself, but makes it visible and creates a paper trail (and a deterrent).

**reconciliation** — periodically comparing the actual state of a system (accounts, entitlements, configuration) against what it's supposed to be, to catch and correct drift from accumulated manual overrides.

**redaction** — removing or hiding a sensitive value entirely rather than showing a masked stand-in. Stronger than data masking — a redacted field shows nothing (e.g., `[REDACTED]`) rather than a partial value.

**Retool** — a low-code platform widely used to build internal admin tools and dashboards on top of existing data sources. The reference "buy" option in build-vs-buy discussions of admin panels, alongside Forest Admin.

**role** — a named bundle of permissions (e.g., "support agent," "billing admin") assigned to people, which is what RBAC assigns access through rather than granting permissions to individuals one by one.

**scope** — the boundaries placed on a privileged capability — which accounts it can touch, which fields it can see, how long it lasts. "Scoped" impersonation or access is the opposite of god-mode: it's bounded on purpose.

**separation of duties** — structuring a process so that no single person can both initiate and fully complete a sensitive action alone; different responsibilities are split across different people or roles. The organizational principle behind dual control and maker-checker.

**service account** — a non-human account used by a system, script, or integration to authenticate, as opposed to a named identity used by a person. Needs its own least-privilege scoping since it can't be interviewed about why it did something.

**session banner** — a persistent visual indicator shown while impersonation or act-as mode is active (e.g., a red banner reading "Viewing as customer X"), so staff can't lose track of the fact that they're not in their own account, and can't claim they didn't realize.

**shared admin login** — a single login credential used by multiple staff members, which breaks named identity and makes an audit trail useless for attribution — the anti-pattern all of the identity-related terms in this dictionary push against.

**SSO (single sign-on)** — logging into internal tools using one company-wide identity provider rather than separate per-tool passwords. Makes named identity, MFA, and deprovisioning consistent and centrally enforceable across every internal tool at once.

**standing access** — access that is granted permanently and stays active until someone remembers to revoke it, as opposed to just-in-time access. The default state that access reviews and deprovisioning exist to clean up.

**subject** — the customer or user whose account or data a privileged action affects. Paired with "actor" in an audit trail so every entry records both who acted and who was acted upon.

**support action** — a privileged action taken through an internal tool to resolve a customer's issue directly — issuing a refund, resetting a password, overriding an entitlement — as opposed to a read-only lookup.

**support console** — an internal tool purpose-built for support/ops staff to look up customer accounts and perform a bounded set of support actions, generally narrower in scope than a full admin panel.

**tamper-evident** — a property of a log where any attempt to alter or delete past entries leaves detectable evidence (e.g., via hashing or chaining entries together), even if the log technically could be edited. A step beyond append-only: append-only prevents easy edits, tamper-evident lets you prove if someone found a way around that.

**threat model** — a structured accounting of who might attack a system, how, and what they'd be after, used to decide which controls (logging, scoping, approval workflows) are actually worth building for a given internal tool.

**time-box** — placing a hard expiration on an access grant (an impersonation session, a break-glass grant) so it ends automatically rather than relying on someone to remember to revoke it.

**view-as** — a read-only impersonation mode where staff see the product exactly as a customer would, without being able to take actions on their behalf. Lower blast radius than act-as, since it can't produce side effects.
