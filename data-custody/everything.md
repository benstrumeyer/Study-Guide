Data Custody. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/high-level-lesson.md)
5. [Custody Is Earned Not Granted](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/lessons/L01-custody-is-earned-not-granted.md)
6. [Never Destroy The Source](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/lessons/L02-never-destroy-the-source.md)
7. [Every Operation Is Reversible](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/lessons/L03-every-operation-is-reversible.md)
8. [Manage Blast Radius](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/lessons/L04-manage-blast-radius.md)
9. [Completing The List](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/lessons/L05-completing-the-list.md)
10. [Chain Of Custody In Motion](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/lessons/L06-chain-of-custody-in-motion.md)
11. [Secret Custody](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/lessons/L07-secret-custody.md)
12. [Non Production Data](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/lessons/L08-non-production-data.md)
13. [When It Goes Wrong](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/lessons/L09-when-it-goes-wrong.md)
14. [Building A Custody Culture](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/lessons/L10-building-a-custody-culture.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/data-custody/dictionary.md)


Part 1. Index.

Data Custody.

Custody is earned and held, not granted. This guide is for anyone who will run a query, a migration, or a script against data that describes real people and belongs to someone else's system of record, a treatment record, an account balance, a customer table someone trusted you to touch and nothing more. The credential you were handed is a liability you accepted, scoped to a task, not a badge of standing. Holding it well is a discipline, not a personality trait, and the discipline rests on three seed principles: never destroy the source (copy, verify, and only then remove, never move blind), keep every operation reversible (write the undo before the do, because "we have backups" is a hypothesis until it's been restored), and manage blast radius (a lost WHERE clause should cost you a mistake, not an incident). This guide completes the list those three principles start, carries it through the messiest terrain, data in motion, secrets, non production copies, the moment you exceed your own custody, and ends with how to make the discipline durable across a team instead of dependent on one careful engineer.

Every principle here is paired with an artifact someone else can check: a verification report, a rollback script, a row count, a scoped credential's expiry. If it can't be checked, it isn't proven.

This is engineering guidance, not legal advice. What "personal data" and "PII" actually are, and their lifecycle from collection to deletion, belongs to./data privacy pii lifecycle/ index.md. Which legal regimes apply, their specific obligations, and jurisdictional detail belong to./privacy compliance law/ index.md. This guide does not re teach either, it teaches the operating discipline of holding the data once you have access to it.

Start here.

Read the ladder in order, each rung assumes the ones before it. If you already run migrations against production, start at lesson 02; if you're new to holding any real data at all, start at lesson 01. Lessons 06, 09 are the advanced terrain (movement, secrets, non prod, and failure) and lesson 10 is how a team keeps all of it once you're not the only one enforcing it.

The ladder.

Companion guides./data privacy pii lifecycle/ index.md, what counts as PII and personal data, and its lifecycle from collection through deletion./data protection/ index.md, the technical controls (encryption, access control, key management) that custody discipline relies on./privacy compliance law/ index.md, the legal regimes (GDPR, HIPAA, state law) and their specific obligations./secrets management/ index.md, the storage mechanics for credentials and keys; this guide covers the custody posture around them./database migrations schema evolution/ index.md, the mechanics of running a safe migration; this guide covers the auditable record around it./test data management/ index.md, the tooling and processes for masking, subsetting, and synthetic data generation./incident response/ index.md, handling a declared incident from that point onward./processes/ index.md, the runbooks and repeatable procedures custody habits get written into./occupational hazards/ index.md, the wider set of ways engineering work goes wrong under pressure./production access discipline/ index.md, the access granting and credential issuance side of the custody relationship.


Part 2. Rubric.

Data Custody, Rubric.

Ten levels, matched to the ten rungs. Each names what you can do unaided, what you cannot yet do, and the behavioural observable, the thing someone watching you work would actually see. Custody is judged by behaviour under pressure, not by what you can recite, so the observables matter more than the knowledge claims.

Map: index.md concepts: concepts.md vocabulary: dictionary.md tooling: tools.md failure modes: debug.md.
This rubric assesses engineering practice, not legal competence. Nothing here qualifies you to make a legal determination, that stays with counsel.

Level 1, Access aware.

Unaided: You can state whose data you are holding and why you have access to it. You do not browse production out of curiosity, and you can explain why "I have access" is not the same as "I am trusted."
Not yet: You take the safe path when it is pointed out to you, not because you spotted the risk yourself. You would not notice an unsafe operation in someone else's plan.
Observable: Asked why you ran a query against production, you can name the task it served. You have never screenshotted a real record into chat.
Rung: L01

Level 2, Copies, never moves.

Unaided: You structure data moving work as copy becomes verify becomes remove, with the removal as a separate later step. You retain the source until the destination is proven, and you know that "the job succeeded" is not proof.
Not yet: Your verification is shallow, a row count and a glance. You would miss a silently failed type coercion showing up as a newly null column.
Observable: There is a retained source snapshot and a verification output in the ticket before anything is deleted. You have said out loud, at least once, "let's leave the old table for a week."
Rung: L02

Level 3, Reversible by default.

Unaided: You write the undo before the do and can answer "if this is wrong in an hour, what exactly do I run?" with a command, not a plan to figure it out. You use soft delete, explicit transaction boundaries, and pre change row snapshots as routine.
Not yet: You rely on backups you have not personally restored. You have not timed a recovery.
Observable: Rollback commands appear in your tickets before execution. You pause between a write and its commit to check the affected count.
Rung: L03

Level 4, Blast radius conscious.

Unaided: You count before you delete, LIMIT before you scan, run against 1% before 100%, and batch with a throttle and a stop condition. You request the narrowest credential the task needs and give it back.
Not yet: You manage blast radius in your own work but do not yet design systems so that other people's mistakes are bounded.
Observable: Your destructive work leaves a trail of counts at each escalation step. You have declined a standing production credential in favour of a scoped, time bounded one.
Rung: L04

Level 5, Principled, with proof.

Unaided: You can state the full principle set, least data, provenance, minimisation, no silent mutation, attributable action, retention and deletion, lawful basis, encryption including temporary copies, third party custody, deletion that survives the architecture, and pair each with the artifact that proves it. You correctly distinguish pseudonymisation from anonymisation and do not claim masking removes GDPR scope.
Not yet: You hold the principles personally but have not made them checkable for anyone else.
Observable: You push back on a against a sensitive table and offer the column list instead. You ask "what is the lawful basis for this use?" before building the analytics query.
Rung: L05

Level 6, Custodian in motion.

Unaided: You run a cross system move that leaves a movement record: counts with variances explained by named rules, checksums, aggregate and null rate comparison, referential integrity re checked, every temporary copy inventoried and confirmed destroyed. You verify during the move as well as after it.
Not yet: Your reconciliation is partly manual and would not hold at ten times the volume.
Observable: After a migration you can point at a document, not a memory, that says what moved and where every copy went. No orphan dump files exist on your machine.
Rung: L06

Level 7, Trusted with the keys.

Unaided: You treat credentials as sensitive data in their own right, scoped, checked out, expiring, never at rest on a laptop. You rotate on a schedule and have timed it. On a leak you rotate first and clean history second, and you know that scrubbing git history invalidates nothing.
Not yet: You handle your own secret hygiene well but have not yet built the organisational rotation routine or the scanning pipeline.
Observable: You are the person who says "rotate it now, we'll deal with the commit after." Your shell history and files contain no production credentials.
Rung: L07

Level 8, Ends the prod copy habit.

Unaided: You can prove, with a query rather than a belief, whether a lower environment holds real personal data, and you drive it to a state where it does not. You choose correctly between masking, tokenisation, subsetting and synthetic generation for a given use, and you treat subsetting as a required minimisation control rather than an optimisation. You hunt shadow data in logs, analytics tables and backups.
Not yet: You can fix the environments in front of you; you have not yet made "no unmasked production data leaves the boundary" an enforced property of the pipeline.
Observable: You have personally killed a staging refresh that copied production raw, and replaced it with something usable. You ask "what's in the logs?" during design, not after.
Rung: L08

Level 9, Discloses under pressure.

Unaided: You recognise the moment you have exceeded your custody, including the quiet versions. You contain without destroying evidence, and you disclose immediately to a named person, before you fully understand it, before you have a fix, and knowing that notification clocks may already be running and the operative rule is the shortest applicable deadline.
Not yet: You behave correctly in an incident but have not yet built the conditions that make other people report early.
Observable: You have told someone about your own mistake within the hour, in writing, with no minimising language. You did not "just quietly fix it first."
Rung: L09

Level 10, Sets the standard.

Unaided: You write a team's custody principles in checkable form, move as many as possible into automation (secret scanning, non prod sensitivity scans, migrations gated on a rollback file, expiring credentials), and run the pre flight review before anyone is handed production credentials, with a recorded decision. You teach reflexes by performing them visibly, especially when inconvenient. You hold the line when delivery pressure argues for the shortcut, and you do it with a concrete safer alternative and an honest cost rather than a refusal.
Not yet: Nothing at this level is finished, the culture decays without maintenance, and the observable is whether it survives your absence.
Observable: Someone else on the team catches an unsafe operation using a checklist you wrote. A junior who has never been coached by you directly still counts before deleting. You have said "not today" in a room where it cost you something, and you were still the person they handed the credential to next quarter.
Rung: L10

How to use this. Self assess honestly at the level where the observable is true of your last three months, not the level whose description you agree with. The gap between "I know I should write the undo first" and "my last three tickets contain undo commands" is the entire subject of this guide. Related standards of practice: engineering safely, risk management, incident response.


Part 3. Concepts.

Data Custody, Concepts.

The load bearing idea: custody is earned and held, not granted. Somebody hands you a production connection string. That act creates access, not trust. Trust is the thing you demonstrate afterwards, continuously, in the shape of your operations, that you copied rather than moved, that you can undo what you did, that a mistake at 2am would have touched a thousand rows rather than a hundred million. Data custody is the discipline of holding data that belongs to other people: the principles you commit to before you touch anything, the artifacts that prove you held them, and the way you behave when you are the one person in the room with the credential. The seed for this guide is a staff engineer's framing, you're not deleting the source; your operations are reversible; manage blast radius. list goes on. Rung 5 is where that list gets completed and made defensible.

This is engineering guidance, not legal advice. Regimes are described qualitatively; every specific deadline, threshold, and obligation must be checked against current law and your organisation's counsel.

Companion guides, this one does not re teach them. What PII is and how it flows: data privacy pii lifecycle. Controls that protect data at rest and in transit: data protection. The legal regimes themselves: privacy compliance law. The mechanics of executing a migration safely: processes. Schema change: database migrations schema evolution. Storing and serving secrets: secrets management. Building safe test fixtures: test data management. What to do once an incident is declared: incident response. This guide is the ethic and operating discipline that sits above all of them.

Full ladder and file map: index.md self assessment: rubric.md vocabulary: dictionary.md the one sitting version: high level lesson.md.

Rung 1, Beginner Custody is earned, not granted.

Cluster: Foundations, the duty of care
Handle: Write a one page custody statement for a system you already have access to: whose data it is, what you are permitted to do with it, what you would never do without asking, and who you tell if you get it wrong. Show it to the person who granted you the access and ask them to correct it.

"I have access" and "I am trusted" are different states, and conflating them is the single most common failure of judgement among competent engineers. Access is a row in an IAM policy, it can be provisioned by a busy admin in thirty seconds and it says nothing about whether you understand what you are holding. Trust is the inference other people draw from a track record of operations that were bounded, reversible, and disclosed. The data in a telehealth database is not "the users table"; it is the fact that a specific named person sought treatment for a specific condition on a specific date, and that person never met you. In a wealth management context the equivalent row reveals someone's net worth, their dependants, and their divorce. You are holding facts people would be harmed by having published, and you are holding them on behalf of someone who promised those people it would not happen.

The practical consequence is that custody imposes duties that exist even when nobody is watching and no rule names them. You do not browse. You do not out of curiosity. You do not screenshot a record into Slack to illustrate a bug. You do not pull a copy onto your laptop because it is easier to work with locally. Each of these is legal adjacent in ways that vary by jurisdiction and contract, privacy compliance law covers the regimes, but the reason to refuse them is not primarily legal. It is that the credential you were handed is a statement someone made about your character on your behalf, and every unnecessary read spends it. Junior engineers get this wrong by treating access as a reward. The mature framing is that access is a liability you accept, and the goal is to hold as little of it, for as short a time, over as narrow a surface as the work actually requires.

Rung 2, Novice Never destroy the source.

Cluster: The three named principles
Handle: Take any data moving task you own and rewrite it as three separately runnable steps, copy, verify, then (later, separately) remove, where the removal step is a different script, run on a different day, gated on the verification artifact. If you cannot split it, you do not yet have a safe operation.

The first principle is the cheapest insurance in engineering: the source system stays intact and authoritative until the destination is proven. A MOVE is a COPY and a DELETE fused into one transaction so you cannot inspect the gap between them. Splitting them buys you the most valuable thing in any migration, time in which both copies exist and disagreement is still detectable. In practice this means rather than anything that mutates or truncates the source; it means pg dump to a retained artifact rather than a streamed pipe you cannot re run; it means that if the destination is a new Mongo collection and the source is SQL Server, the SQL Server rows are still there, unmodified, a week later. The cost is storage. Storage is cheaper than an irrecoverable loss of client records by several orders of magnitude, and that trade is not close.

The load bearing word is verified, and most engineers use it far too loosely. "The job said success" is not verification, it means the job did not throw. Verification is an independent measurement of the destination compared against an independent measurement of the source: row counts per table and per partition, with any difference traced to a named transformation rule rather than shrugged at; checksums or hashes over key fields; aggregate sums over numeric columns where money or quantities are involved; null rate comparison per column, since a silently failed type coercion shows up as a column that is suddenly 40% null; referential integrity re checked on the target; and a spot check of specific known records end to end. Rung 6 makes this concrete. The rule that ties it back: nothing is deleted from the source until a verification artifact exists that a second person could read and independently agree with. If the only evidence that the copy is good is your memory of watching it run, the source stays.

Rung 3, Novice Every operation is reversible.

Cluster: The three named principles
Handle: Before running anything that writes to production, write the undo first, the literal script or command you would run if this is wrong in one hour, and paste it into the ticket. If you cannot write it, the operation is not ready.

Reversibility is designed, not discovered. The discipline is to write the rollback before the roll forward and to be honest about whether it actually works. A common self deception is "we have backups." A backup you have never restored is a hypothesis. The question is not does a backup exist but what is the exact sequence of commands, and how long does it take, and when did someone last do it successfully? Postgres gives you point in time recovery via a base backup plus continuous WAL archiving, replaying to a target timestamp, with pg verifybackup available to validate backup integrity without a full restore; MySQL does the equivalent through binlog replay after a base backup. Whatever the engine, the practice that converts hypothesis into fact is the same: restore into a throwaway scratch database, compare row counts, spot check known records, then tear the scratch environment down, on a schedule, timed and documented, not the first time you need it.

Below the backup layer sit the cheaper reversibility habits, and they carry most of the daily load. Soft delete before hard delete, set deleted at and let a separate, later, deliberately boring job do the physical removal, so the window between "removed from the app" and "unrecoverable" is days rather than milliseconds. Append only thinking, a corrections row is recoverable in a way an in place UPDATE is not, which is why financial ledgers do not overwrite. Explicit transaction boundaries with a deliberate inspection between the write and the commit, so a wrong row count is caught before it is durable. Snapshot the specific rows you are about to touch into a side table first, keyed by primary key, so the undo is a join rather than an archaeology project. The honest test for the whole rung: if this is wrong in an hour, what exactly do I run? An answer that starts with "well, we'd have to figure out." means the operation is not reversible and should not run yet. Related failure handling patterns live in resilience failure handling.

Rung 4, Intermediate Manage blast radius.

Cluster: The three named principles
Handle: Convert one destructive query you would otherwise run whole into the four step ladder: with the exact predicate becomes and read the rows becomes run against 1% in an explicit transaction and inspect before commit becomes batch the remainder with a throttle and a stop condition. Record the count at each step.

Blast radius is the question how much can one mistake touch?, and it is the principle that separates a bad afternoon from a company ending incident. The two live one keystroke apart: and differ by a clause you can lose to an autocomplete. Containment is structural, not attentional. You cannot solve it by being careful, because everyone intends to be careful and the incidents happen anyway. You solve it by arranging things so that the worst outcome of a lapse is small: predicates validated by counting before executing, LIMIT habits so an unbounded statement is not muscle memory, dry run modes that log intended changes without applying them, batching so a runaway job is caught after 5,000 rows rather than 50 million, throttles that leave the database responsive enough to interrupt, and a kill switch you have actually tested.

The other half of blast radius is the credential itself, and this is where custody meets authorization. The surface you can touch should be the narrowest one the task requires: a read only role when you only read; a role scoped to the specific schema or tenant; time bounded, checked out access rather than a standing grant; separate credentials per environment so a config mix up cannot point a staging job at production. In a regulated finance context this generalises to segregation of duties, the person who writes the migration is not the person who approves running it against production, so a single compromised or mistaken actor is insufficient. And note the direction of the pressure: blast radius controls are always the thing someone proposes skipping when a deadline is close, because they make the safe path slower. Holding them under that pressure is Rung 10.

The ladder that keeps a destructive statement from becoming an incident.

Rung 5, Intermediate Completing the list.

Cluster: The full principle set
Handle: Write the team's custody charter: every principle below, each paired with the concrete artifact or command that proves you held it, and each with the name of the person who checks it. A principle nobody can verify is decoration.

His three named principles are the seed; "list goes on" is an invitation. Here is the rest of the list, each stated as a commitment and paired with what makes it checkable:
Least data. Take only the columns and rows the task needs. Checkable: the query you ran is in the ticket, and it names columns explicitly, no against a table containing PHI or account data. Subsetting is a control, not an optimisation.
Provenance. Every row in the destination can be traced to where it came from and which run put it there. Checkable: a source system / source id / load run id triple on migrated rows, and a run log that maps load run id to a timestamp, an operator, and a script version.
Minimisation and masking outside production. Real personal data does not travel to lower environments unmasked. Checkable: a documented masking/subsetting step in the refresh pipeline, plus a scan of the non prod database for known sensitive patterns that returns clean. Rung 8 goes deep.
No silent mutation. Nothing changes production data without leaving a trace. Checkable: the change is either in a migration file under review, or an audited script with a recorded row count; ad hoc UPDATEs typed into a GUI are the thing being ruled out.
Attributable action. Every action is tied to a human, not to a shared admin login. Checkable: individual accounts, session logging enabled, and a query you can run that answers "who read this patient's record last month?"
Defined retention and deletion. Data has an expiry, and deletion actually happens, including in backups, exports, logs, and analytics copies. Checkable: a written retention schedule per data class, and a job whose output shows what it deleted last cycle.
Lawful basis and purpose limitation. There is a stated reason this data is held and this use is within it. Checkable: you can name the purpose for the query you are about to run, and it matches what users were told. Analytics on treatment data is a different purpose from delivering treatment.
Encryption in transit and at rest, including the temporary copies. Checkable: TLS enforced on every connection string; the dump file on disk is encrypted, has an owner, and has a deletion date on it.
Third party custody is still your custody. Handing data to a processor does not hand off the duty. Checkable: a contract, a defined scope, and a deletion commitment you can point at.
Right to be forgotten survives your architecture. Checkable: you can describe, per system, how one person's data is found and removed, including denormalised copies and search indexes.

Two of these deserve a caution flag, because getting them wrong is legally consequential. Pseudonymisation is not anonymisation. Under GDPR, replacing identifiers with a token that can be reversed with additional information leaves the data as personal data, fully in scope; only genuinely irreversible anonymisation, no key, no realistic re identification path, exits scope, and EU supervisory authorities have taken enforcement action against organisations that labelled data anonymised when re identification remained feasible. "We masked it" is not "GDPR no longer applies." Similarly under HIPAA, de identification has two recognised pathways, Safe Harbor (removing a defined set of 18 identifier categories, plus no actual knowledge that the remainder re identifies) and Expert Determination (a qualified expert certifies re identification risk is very small, in a documented, dated report). HHS OCR itself acknowledges neither eliminates re identification risk; both reduce it to a level deemed acceptable. De identification is risk reduction, not risk elimination, and specifics belong to counsel, not to this guide.

Rung 6, Intermediate Chain of custody in motion.

Cluster: Moving data between systems
Handle: Produce a movement record for one real data transfer: what moved, from which system to which, under whose credential, when it started and finished, the source and target counts with any variance explained by a named rule, the checksum comparison, where every temporary copy landed, and the timestamped confirmation that each was destroyed.

Data is most exposed while it is moving. A migration from SQL Server to Postgres produces, in passing, a dump file on someone's disk, a staging table nobody owns, an S3 object with default permissions, a CSV in a Slack thread, and a laptop with a output in. Each of those is a full fidelity copy of the sensitive dataset with none of the access controls the original had. Chain of custody means the movement is a bounded operation with an inventory: you know every place a copy came to rest, and you can prove each one is gone. The discipline that makes this tractable is to route everything through a named staging area with real access controls rather than through wherever was convenient, and to give every temporary artifact an owner and a destruction deadline at the moment it is created.

Integrity verification is the other half, and the technique set is well established: row count comparison between source and target with every variance traced to an explicit transformation rule (dedup, filter) and never left unexplained; checksums or hash totals, SHA 256 is the common choice, over data blocks or concatenated key fields; aggregate sums on numeric columns; null rate checks per column; referential integrity re checks after load; and business rule or calculated field validation where derived values should still agree. Current practice is two phase: continuous checks during the move (live counts, schema drift detection, incremental checksums, all or nothing batch commit) plus a full reconciliation pass after completion. At any real scale this must be automated, manual reconciliation neither scales nor stays honest. The mechanics of executing such a migration are in processes; what this rung adds is the requirement that the movement leaves a written record someone else could audit.

Every copy has an owner and an end; every count has a counterpart.

Rung 7, Advanced Secret custody.

Cluster: Holding the keys
Handle: Run a secret custody drill: pick one production credential, and answer in writing, where does it live, who can read it, when was it last rotated, what breaks if it rotates right now, and what is the exact command sequence to rotate it? Then actually rotate it during business hours and time it.

The credential is itself sensitive data you hold, and it deserves the same custody as the rows behind it. The mechanics of storage, vaults, injection, scoping, belong to secrets management; what this rung adds is the custody posture. A production credential should never come to rest on a laptop: not in a, not in a saved DBeaver connection profile, not in shell history, not in a password manager note that syncs to a phone. It should be checked out for a task, scoped to that task, and expire. When a credential must be long lived, rotation is a routine on a calendar, not an emergency response, because an organisation that only rotates during incidents has never proven its rotation path works, and will discover the broken service dependency at the worst possible moment.

The critical practice, and the one most often gotten backwards: deleting a secret from git history does not invalidate it. Rewriting history with BFG or and force pushing removes the string from the repository; it does nothing to the credential, which remains valid at the source system, and which anyone who cloned or scraped the repo already holds. The correct order is rotate first, clean up second, revoke and reissue at the issuing system, confirm the old value is dead, then deal with the history. The current tooling stack around this is real and worth knowing: Gitleaks for pre commit and CI scanning, TruffleHog for verified secret scanning across git history, GitHub's native secret scanning (with partner auto revocation for registered token types), and GitGuardian for enterprise dashboards and incident workflow in regulated organisations. GitGuardian's 2026 reporting cites on the order of 29 million hardcoded secrets pushed to public GitHub in 2025, a 34% year over year increase, and found that 64% of secrets valid in 2022 remained unrevoked, the gap in most organisations is not detection, it is actually rotating.

Rung 8, Advanced Non production data.

Cluster: The hardest habit to fix
Handle: Take one lower environment and answer: does it contain real personal data? Prove the answer with a query, not a belief. If yes, produce a plan with a date to replace it, masking, subsetting, or synthetic generation, and name what would have to be true for anyone to argue the current state is acceptable.

A copy of the production database in staging is the most normalised bad practice in the industry, and it is a breach waiting for a trigger. Lower environments habitually have weaker authentication, broader developer access, looser network exposure, less monitoring, longer lived snapshots, and no one watching the audit log, which means the same records are sitting behind a fraction of the controls that were promised to the people they describe. Regulators have noticed: GDPR Articles 5 (minimisation) and 25 (protection by design and by default) are the operative hooks, and EU authorities, Spain's AEPD notably, have published specifically on breaches originating in development and pre production environments. The standard framing in current practice is that test environments must not contain unmasked personal data from real users, and where real data must be used, it is masked or pseudonymised first, subsetted to reduce volume, and the use is documented and justified.

The technique set is mature and there is real tooling. Masking substitutes realistic looking fake values irreversibly, right for non prod, since it is not meant to be reversed. Tokenisation replaces identifiers with tokens that map back through a vault; reversible with the right access, standard for payment card numbers, and the basis for PCI scope reduction, systems holding only tokens, with no de tokenisation capability and no ability to affect the cardholder environment, can be treated as out of scope. Synthetic data generation produces statistically representative fake datasets when even masked real data is too risky, which is increasingly the answer for AI training sets. Subsetting reduces the volume copied, not just the sensitivity, a minimisation control in its own right, and the piece teams most often skip. Vendors actively in this space include Tonic.ai, DATPROF, Broadcom Test Data Manager and Synthesized; name them as evidence the category is real, not as endorsements. Two current practice corrections worth internalising: masking alone without subsetting or a minimisation justification is no longer treated as sufficient for non prod copies, and shadow data, PII or card numbers leaking into logs, analytics tables, backups, and non prod copies outside the intentionally scoped environment, is an active gap that annual point in time scope reviews do not close. Construction of useful fixtures is test data management; environment boundaries are environments.

Rung 9, Expert When it goes wrong.

Cluster: Exceeding your custody
Handle: Write your disclosure trigger list before you need it, the specific observations that mean "I tell someone now, today, without waiting to understand it fully", and the named person you tell. Then rehearse saying the first sentence out loud.

The defining moment in custody is not the careful migration; it is the twenty minutes after you realise you ran the update against the wrong environment. What you do in those minutes determines whether this is an incident that gets handled or a career ending one. The recognition step matters first: you have exceeded your custody the moment you have touched data you were not authorised to touch, in a way you were not authorised to touch it, or in a volume you did not intend, and that includes the boring versions, like a query that returned more than you expected, an export that landed in the wrong bucket, or a credential you pasted into the wrong window. Containment comes next: stop the operation, preserve the state, and do not start "fixing" things, because uncoordinated remediation destroys the evidence needed to scope the incident, including the logs that establish what was and was not accessed.

Then disclosure, and the line that has to be drawn brightly: containment is not cover up. Quietly restoring the data and not mentioning it is the failure that turns a mistake into misconduct, because the organisation may have notification obligations that depend on facts only you know, and its clock may already be running. Multiple clocks may run simultaneously, GDPR's notification to the supervisory authority is commonly cited as without undue delay and where feasible not later than 72 hours from becoming aware of a qualifying breach; HIPAA sets a 60 day window from discovery for notifying affected individuals, subject to law enforcement delay and stricter state law; all fifty US states have their own statutes with differing deadlines, and California moved to a fixed 30 calendar day individual notification deadline effective 1 January 2026, illustrating a trend toward fixed clocks. Specifics change and vary, check current law, but the operative practical rule is work to the shortest applicable deadline, and that is impossible if the engineer who knows sits on it for a day. Handling from declaration onward is incident response. What belongs here is the cultural precondition: honest early reporting only happens where reporting a mistake is survivable, which is a thing leadership either builds or destroys, and which Rung 10 asks you to build.

Rung 10, Master Building a custody culture.

Cluster: Setting the standard
Handle: Run a real pre flight custody review before someone on your team is handed production credentials, a written checklist they walk through with you, ending in a decision you record. Then be the person who says "not today" in a meeting where saying it costs something.

Principles that live in one senior engineer's head are a single point of failure. Making them durable means writing them down in a form that is checkable: not "be careful with production" but "the undo script is in the ticket," "counts before and after are recorded," "the credential used was time bounded and scoped," "no unmasked production data left the production boundary." Checkable principles survive turnover, scale to people you have not personally trained, and, crucially, can be enforced by a pipeline rather than by vigilance. Secret scanning in CI, a non prod scan that fails the build when sensitive patterns appear, migrations that will not run without a rollback file present, credentials that expire on their own: every principle you can move from culture into automation is one that stops depending on anyone remembering. The ones that cannot be automated go into review templates and design docs, see design docs adrs and code review.

Teaching juniors is mostly about installing reflexes rather than knowledge: count before you delete, LIMIT before you scan, write the undo before the do, never a shared login, never a production dump on a laptop, tell someone immediately. Reflexes are built by doing the safe version enough times that the unsafe version feels wrong, which means senior engineers must perform the discipline visibly, including when it is inconvenient, because juniors calibrate on what you actually do under pressure rather than what you wrote in the wiki. And pressure is the real test. There will be a release where masking the staging refresh costs two days, or where the fastest fix is a hand typed UPDATE on production during an outage. Holding the line there is not stubbornness; it is understanding that the person whose treatment record or account balance is in that table did not consent to your deadline, and that your ability to argue this credibly, with a concrete safer alternative and an honest cost, not just a refusal, is the thing that makes you the person others trust with credentials. Related: engineering safely, risk management, engineering communication.


Part 4. High Level Lesson.

Data Custody, High Level Lesson.

This is a standalone mini course, built to be read out loud and talked through, on data custody: the set of
commitments you make and keep when someone hands you credentials to data that isn't yours. It is not about what
personal data is, which laws govern it, or the mechanics of running a migration safely, those live in
data privacy pii lifecycle, privacy compliance law,
data protection, and processes/data migration safety.
This guide is the ethic underneath all of that: the discipline of holding other people's data well, and the
behavior you owe when you are the one who currently has the keys.

The teaching this guide expands comes from a staff level engineer's own words, kept verbatim because the framing
matters: "Data Custody, principles to follow and hold when handling sensitive data. if you're moving data
between databases, you have to ensure certain things before you can be trusted with credentials. you're not
deleting the source. your operations are reversible. manage blast radius. the list goes on. how secret
custody is handled." The load bearing idea is a single word choice: custody, not access. Access is a grant.
Custody is a standard of behavior demonstrated continuously, revocable not because a permission expired but
because trust did. This guide takes the three named principles, don't delete the source, keep operations
reversible, manage blast radius, as the seed, and completes the list he explicitly left open.

Read through once start to finish for the shape of the whole discipline. Then use it as a reference: before you
touch a production credential, before you run a migration, before you say yes to a copy of real data landing in a
lower environment, before you have to decide what to do in the twenty minutes after something goes wrong.

Part 1, Custody Is Earned, Not Granted.

Start with the distinction that the rest of this guide depends on. Access is a row in an IAM policy, a
connection string in a secrets vault, a role granted in a database. It is binary and mechanical, you either have
the credential or you don't. Trust is different. Trust is an inference someone draws from a track record: this
person has handled sensitive systems before and nothing bad happened, so it's reasonable to believe nothing bad
will happen this time either. Access is granted once, in a moment. Trust is earned continuously, and it can be
spent down by a single lapse faster than it was built up over months of careful work.

Custody sits at the intersection: it is the ongoing, demonstrated exercise of access in a way that keeps earning
the trust that access was extended on. You do not get to treat a credential as a fixed possession once someone
hands it to you. Every session you use it is another data point in whether the inference "this person can be
trusted with this" continues to hold.

This matters because the failure mode custody discipline exists to prevent is not usually malice. It's drift.
Someone with legitimate access to a production database starts using because it's faster than writing
an explicit column list. They screenshot a row into a Slack thread to show a teammate what a bug looks like, because
that's the fastest way to communicate it. They pull a small CSV export onto a laptop "just for this one debugging
session" and forget to delete it. None of these is a breach. All of them are the kind of behavior that, noticed as
a pattern over time, is exactly what makes someone not trustworthy with the next credential, because the duty
of care that applies when a system is watching (query logs, DLP scanners, review) is not different from the duty
of care that applies when nobody is watching. If your discipline changes based on whether you think you're being
observed, you don't have a discipline; you have a performance.

Concretely: no browsing rows out of curiosity when your task didn't require them, no against a table
with sensitive columns when a named list would do, no screenshots of real records into chat tools even to a
trusted colleague, a screenshot is an uncontrolled copy the moment it's taken, and no copies onto a personal
laptop, ever, regardless of how temporary you intend it to be, because "temporary" is a promise about your own
future discipline and those promises erode under deadline pressure.

Ground this in the two domains you actually work in. In telehealth, the row behind the abstraction "a patient
record" is a named person's mental health visit, their medication, the date they called in scared about a
symptom. When you query that table you are not manipulating data, you are looking at somebody's Tuesday. In
wealth management, the row is someone's entire net worth, their beneficiaries, sometimes the fact that they're
quietly supporting a dependent nobody else in the family knows about. The abstraction of "PII" or "financial
data" does you a disservice if it lets you forget the query result is a fact about a specific, named human being
who did not choose you as the person who gets to see it. They chose to trust an institution, which is trusting
you with a fraction of a second of exposure to what it holds.

That reframes what a credential actually is. It is not a reward for seniority, and it is not a badge that says
you've arrived. It's a liability you have agreed to accept on behalf of someone else's data, and the correct
posture toward a liability is to hold as little of it, for as short a time, as the job in front of you actually
requires. This is the narrowest surface, shortest time rule, and it will come back explicitly in the blast radius
principle later, but it starts here, as a mental stance, before it becomes a technical control.

The checkable practice: write a one page custody statement for a system you already have access to today. What
data does it hold, in the two sentences you'd use to describe it to someone who's never seen the schema? What is
the narrowest thing you actually need to do your job in it? What would you have to justify if the person who
granted you access asked you to explain, right now, why you still have it? Then hand that page to the person who
granted the access and ask them to correct anything you got wrong about scope or duration. If they can't
articulate why you have the access either, that's a finding worth surfacing, not a technicality to let slide.

This is lessons/L01 custody is earned not granted in the full
ladder, and it does not re teach what personal data is or which regime governs it, for that, see
data privacy pii lifecycle and
privacy compliance law.

Part 2, The First Principle: Never Destroy the Source.

The staff engineer's first named commitment, verbatim: "you're not deleting the source." This sounds almost too
obvious to need saying until you notice how naturally a MOVE operation invites you to violate it. A MOVE is really
two operations fused into one, copy, then delete, and the fusion is exactly the problem, because it removes the
window in which you could have caught a disagreement between the two copies. Once the delete has run, there is no
"original" left to check the copy against. Whatever silent corruption happened during the copy is now the only
version of the truth that exists.

The discipline is to refuse the fusion. Split every data moving operation into three steps that can each be run,
inspected, and, critically, stopped between, on different days if you want: copy, verify, and only then
remove, gated on a verification artifact existing that you could show someone else. This costs more storage and
more operational ceremony than a one shot move. That's the trade made on purpose: paying in disk space and
calendar time to buy the property that a mistake is still recoverable after you've made it, rather than gone the
moment it happened.

Mechanically, this looks different depending on the systems, but the shape repeats. Moving rows within or between
relational systems, prefer over any statement that mutates the source
as a side effect of the copy, the source table doesn't even see a write. Taking a full database snapshot before
a schema change or an environment refresh, use pg dump to a retained file that lives somewhere durable, not
piped directly into a restore with nothing kept, a streamed pipe with no artifact at rest gives you no fallback
if the restore side has a problem you don't notice until later.

SQL Server Postgres, one table, copy step only.
Nothing in the source is touched. Nothing is deleted yet.
INSERT INTO postgres target.claims (claim id, member id, amount, filed date)
SELECT claim id, member id, amount, filed date
FROM sqlserver source.dbo.claims
WHERE filed date = '2025 01 01';

Postgres Mongo, same shape conceptually: read source,
write target, source is untouched until a verification
artifact exists and a human has looked at it.
(application level ETL job, not a single SQL statement,
but the sequencing discipline is identical)

The heart of this lesson, and the place most teams quietly cheat, is what "verified" is allowed to mean. A job
that completes without throwing an exception has told you it didn't crash. It has told you nothing about whether
the data on the other side is correct. "The job said success" is the single most dangerous sentence in a data
migration, because it sounds like verification and is actually just the absence of a crash.

Real verification is independent measurement performed against both sides, not trust in what the pipeline reported
about itself. That means: per table and per partition row counts on source and target, with every variance
explained by a named transformation rule, "we filtered out soft deleted rows, that accounts for the 340 row
difference" is a real explanation; an unexplained gap is not evidence of a bug you haven't found yet, it needs to
be treated as one until proven otherwise. It means checksums over key fields, so silent corruption in a column
that happens to preserve row count doesn't slip through. It means aggregate sums on money columns specifically, if this is a claims table or an account balance table, sum the amount column on both sides and diff the totals,
because a bug that misroutes a handful of individual values will often still get row counts right but never gets
the sum right. It means a per column null rate comparison: if a coercion silently fails partway through a
migration, a date format that doesn't parse, a type cast that swallows an error, the column doesn't error out,
it just quietly fills with nulls, and a column that was 2% null in the source and is suddenly 40% null in the
target is telling you exactly where to look. It means a referential integrity check on the target after load,
because a migration that preserves row counts on every table individually can still produce orphaned foreign keys
if the load order was wrong. And it means end to end spot checks: pick a handful of records you know by name, this member, this account, this exact claim, and manually confirm every field made the trip correctly.

The rule that ties it together: nothing is deleted from the source until a verification artifact exists that a
second person, someone who wasn't in the room while you ran the migration, could look at and independently agree
the move was clean. Not "I checked it and it looked fine" typed into a Slack message after the fact, a
reproducible artifact: the query results, the row counts, the checksum comparison, saved somewhere durable,
attached to the ticket.

The copy verify remove sequence, with the time gap between steps made explicit rather than collapsed.

This is lessons/L02 never destroy the source.

Part 3, The Second Principle: Every Operation Is Reversible.

The second named commitment: "your operations are reversible." The discipline here is to design the undo before
you run the do, write the rollback first, paste it into the ticket alongside the change, and treat "I don't know
how I'd undo this" as a hard stop, not a risk you'll accept and figure out later. If you cannot write the reversal
right now, the operation is not ready to run, full stop.

This principle exists to attack a common self deception: "we have backups." Said in a planning meeting, it sounds
like a safety net. Interrogated, it's usually a hope rather than a fact. A backup you've never restored is not a
safety net, it's a hypothesis about one. The question that matters isn't "do backups exist" but "what's the exact
command sequence to restore one, how long does it take, and when did that sequence last actually succeed,
verified, not assumed." If nobody can answer all three with a date attached, you don't have working backups; you
have files you're hoping are backups.

Point in time recovery is the mechanism that makes "reversible" concrete for whole database mistakes, and it's
worth understanding honestly rather than treating as a magic phrase. In PostgreSQL, PITR works by taking a base
backup and then continuously archiving the write ahead log (WAL); recovery replays that WAL stream forward from
the base backup to whatever target timestamp you choose, which is what lets you say "restore to exactly 2:14pm,
one minute before the bad migration ran." pg verifybackup confirms a backup's internal integrity without paying
the cost of a full restore, worth running periodically even between full restore drills. In MySQL, the
equivalent is binary log replay: a base backup, then binlog events replayed forward to reach an arbitrary point in
time. (SQL Server supports point in time recovery too, via its own full plus log backup chain, treat the exact
mechanics as something to verify against current SQL Server documentation rather than something this guide
asserts.)

Knowing the mechanism isn't the same as trusting it in the moment you need it, which is why the restore drill is
not optional ceremony, it's the only way "we have backups" converts from hope into fact. On a documented,
recurring schedule (monthly is a common cadence), actually restore the most recent backup into a throwaway scratch
database. Compare row counts against production. Spot check a handful of records you know by name. Confirm the
restore's timestamp is where expected. Then tear the scratch environment down. If this drill isn't happening, "we
have backups" is a belief, not a verified claim, and the distinction becomes expensive to learn mid incident.

Full restores are the expensive, occasional insurance policy. Most of the reversibility work in ordinary day to day
operation is cheaper and happens far more often, and it carries most of the actual load:

Soft delete, with a boring hard delete later. Mark a row deleted with a flag and a timestamp; let an actual
DELETE happen on a schedule, days or weeks later, as an unglamorous scheduled job, once nobody has needed the row
back.

soft delete: reversible, cheap, immediate
UPDATE accounts
SET deleted at = now, deleted by = 'svc cleanup job'
WHERE account id = 88214;

the hard delete is a separate job, run on a schedule,
operating only on rows soft deleted long enough ago
DELETE FROM accounts
WHERE deleted at IS NOT NULL
AND deleted at now interval '90 days';

Append only / corrections row thinking, the way financial ledgers have always handled this problem: you never
edit a posted transaction, you append a correcting entry that nets against it, so the full history, including the
mistake, remains reconstructable. This is a durable pattern worth adopting anywhere financial correctness matters,
not just in accounting systems literally.

Explicit transaction boundaries with an inspection step between the write and the commit, never run an
UPDATE or DELETE against anything that matters without a transaction wrapped around it, and never commit
without looking:

BEGIN;
UPDATE claims SET status = 'closed' WHERE tenant id = 42 AND status = 'pending review';
STOP. Look at the row count returned. Does it match what you expected?
Select a few rows and eyeball them here, inside the open transaction.
Only then:
COMMIT;
or, if anything looked wrong:
ROLLBACK;

Snapshotting affected rows by primary key into a side table before you touch them, so the undo, if you need
it, is a join back to the snapshot rather than a reconstruction from memory:

CREATE TABLE claims pre update 20260805 AS
SELECT FROM claims WHERE tenant id = 42 AND status = 'pending review';
now run the update; if it's wrong, the undo is:
UPDATE claims c SET status = s.status
FROM claims pre update 20260805 s WHERE c.claim id = s.claim id;

The test that ties all of this together, and the question to ask yourself before running anything against data
that matters: if this turns out to be wrong in an hour, what exactly do I run? If you can't answer that in one
sentence, right now, before you've run anything, you're not ready to run it. Cross link:
resilience failure handling covers the broader discipline of designing
systems that fail gracefully; this principle is specifically about designing your own operations to be undoable.

This is lessons/L03 every operation is reversible.

Part 4, The Third Principle: Manage Blast Radius.

The third named commitment: "manage blast radius." The distance between
and is a single missing clause, one dropped WHERE, one bad copy paste, one autocomplete
that finished the statement before you meant it to. Blast radius management starts from an uncomfortable but
important premise: everyone intends to be careful, and incidents happen anyway, constantly, to careful people.
That means containment has to be structural, built into the shape of how you're allowed to operate, rather than
something you achieve by trying harder or paying closer attention. Attention runs out. Structure doesn't.

The reflex worth installing is a four step ladder, run every time before an operation that mutates or removes data
at any real scale, and run in this order without skipping a rung:
Count first. Run with the exact predicate you're about to use to mutate or delete.
Not an estimate, not "about a thousand rows probably", the actual number, from the actual predicate.
Look at the rows. with that same predicate, and actually read what comes back. Not
glance, read. Does this look like the population you expected to be touching?
Trial at small scale, inside a transaction, inspect before committing. Run the real operation against
roughly 1% of the target set, inside an explicit BEGIN, and look at what happened before you decide to keep
it or roll it back.
Batch the remainder with a throttle and a stop condition, recording the count at each batch, so a bad batch
halfway through stops the whole run rather than silently completing against everything.

Step 1: count
SELECT COUNT FROM claims WHERE tenant id = 42 AND status = 'pending review';

Step 2: look
SELECT FROM claims WHERE tenant id = 42 AND status = 'pending review' LIMIT 10;

Step 3: trial, transactional, inspected
BEGIN;
UPDATE claims SET status = 'archived'
WHERE tenant id = 42 AND status = 'pending review'
AND claim id IN (SELECT claim id FROM claims
WHERE tenant id = 42 AND status = 'pending review'
ORDER BY random LIMIT 50);
inspect, then COMMIT or ROLLBACK

Step 4: batch the rest, throttled, with a recorded count per batch,
and a condition that halts the loop if a batch's affected row count
doesn't match what was expected

Add two more structural habits on top of the ladder. A dry run mode, wherever the operation supports one, that
logs exactly what it would change without applying anything, cheap insurance that costs almost nothing to build
in and catches an enormous share of "wait, that's not what I meant" before it happens. And a kill switch that has
actually been tested, not a theoretical "we could stop it if we needed to," but a control you have exercised at
least once so you know it actually halts the operation mid run rather than finishing the current batch and
pretending to stop.

The second half of managing blast radius is realizing the credential itself is a blast radius control, not just
the queries you write with it. A read only role, granted whenever the task at hand is genuinely read only, makes
an entire category of mistake structurally impossible rather than merely unlikely. Scoping a credential to a
single schema or a single tenant means a mistake in the predicate can only ever reach that tenant's rows, never
another customer's. Checked out, time bounded access, granted for the duration of a specific task and expiring
automatically afterward, is a meaningfully different risk profile from a standing grant that sits active whether
or not anyone is using it that week. Separate credentials per environment, with nothing shared between staging and
production, means a config file pointed at the wrong place fails to connect rather than quietly succeeding against
production. And in a regulated finance context specifically, segregation of duties matters structurally: the
person who authors a migration should not be the same person who approves it running, because self approval
collapses exactly the check that catches the mistake before it ships.

The escalation ladder, each rung must complete and be inspected before the next begins.

Name the pressure explicitly, because it's the actual reason this principle gets violated: these controls are
almost always the first thing someone proposes cutting when a deadline is close. "We don't have time to batch
this, let's just run it against everything" is the sentence that precedes most large scale data incidents. The
discipline is holding the ladder specifically when it's inconvenient, because that's the only time it's actually
doing its job, nobody needs a blast radius control on the easy, low stakes day. Cross link:
authorization for the access control mechanics behind scoped credentials, and
multi tenancy for how tenant isolation is supposed to hold at the schema and
application layer.

This is lessons/L04 manage blast radius.

Part 5, Completing the List: The Full Principle Set.

The source teaching ends with "the list goes on," naming three principles explicitly and leaving the rest as an
acknowledged gap. This is the rung that closes the gap, every remaining commitment stated in the same shape as
the first three: as something you commit to, paired with a checkable artifact and a named person who could check
it, because a principle nobody can verify is decoration, not discipline.

Least data. Query for exactly the columns the task requires, named explicitly in the ticket before you start, never against a table with PHI or account holder columns. Subsetting is a control here, not an
optimization; you take less because holding less is safer. Checkable: the column list is written in the ticket
before the query runs, and a reviewer can compare the query against it.

Provenance. Every migrated row carries where it came from: a source system, source id, and load run id
on the row itself, plus a run log mapping each load run id to the operator, timestamp, and script version.
Checkable: given any row in the target, you can answer "which run produced this, who ran it, what version"
without guessing.

Minimization and masking outside production. Anything that isn't production doesn't get unmasked real data by
default, masking or subsetting is a documented pipeline step, not an afterthought. Checkable: a scan of a
non production environment for sensitive patterns (real looking SSNs, emails, account numbers) comes back clean,
and you can point to the step that ensured it.

No silent mutation. A change to data that matters lives in a reviewed migration file, or an audited script
that recorded a row count, never an ad hoc UPDATE typed into a GUI client against production with no record
left. Checkable: for any change, a file in version control or a logged execution with a row count exists, not
just memory of having done it.

Attributable action. Individual accounts, not shared logins, with session level logging, such that "who read
this patient's record last month" has a specific answer. Checkable: run that query and get a named person back,
not "someone on the team, probably."

Defined retention and deletion. A written schedule, per class of data, for how long it's kept and when it's
deleted, and a job whose output shows what it deleted, covering backups, exports, logs, and analytics copies too.
Checkable: the schedule exists as a document, and the last deletion run produced a list of what it removed, not
a silent "done."

Lawful basis and purpose limitation. The reason you're allowed to hold data for one purpose doesn't
automatically extend to a different purpose, analytics on treatment data is a different use than delivering the
treatment was, and each needs its own justification. Checkable: for any new use of an existing dataset, someone
can name the basis, not just point back to the original collection.

Encryption in transit and at rest, including temporary copies. TLS enforced end to end, and, the part that
gets missed, every temporary artifact, including a pg dump file sitting on a staging box for an afternoon, has
an owner and a deletion date. Checkable: pick any dump or export file that exists right now; it should have a
named owner and a scheduled destruction date.

Third party custody is still your custody. Handing data to a vendor or downstream service does not transfer
the duty of care, its exposure through a third party is still your exposure to account for.

The right to be forgotten has to survive denormalized copies and search indexes. A deletion touching only the
primary table and leaving the person's data in a search index, cache, reporting table, or old export hasn't
honored the request. Checkable: after processing a deletion, search every downstream copy you know about.

Two cautions here carry real legal weight and deserve to be stated precisely rather than glossed. Pseudonymisation
is not anonymisation. Under GDPR Article 4(5), pseudonymised data, identifiers swapped for tokens that can be
reversed given additional information held somewhere, remains personal data, fully in scope of the regulation.
Only genuinely irreversible anonymisation, where no key exists anywhere that could re link the data to a person,
exits GDPR scope entirely. This distinction is not academic: EU supervisory authorities have taken enforcement
action against organizations that labeled data "anonymised" when re identification was still technically feasible.
Calling something anonymised when it's actually pseudonymised is a compliance failure waiting to be discovered, not
a shortcut.

HIPAA de identification has two recognized paths, and neither eliminates risk. Safe Harbor removes a defined
set of 18 identifier categories from the dataset, the categories themselves aren't itemized here since the exact
list is worth confirming against current HHS guidance directly, but the mechanism is: strip those categories, plus
have no actual knowledge that what remains could still re identify someone. Expert Determination is the other
path: a qualified expert applies statistical methods and formally, in writing, certifies the re identification risk
is very small, more effort, but it lets you keep more granularity (partial dates, broader but not absent
geography) than Safe Harbor allows. HHS OCR itself acknowledges neither pathway eliminates re identification risk
entirely, both reduce it to a low, acceptable level. The honest framing to hold onto: de identification is risk
reduction, not risk elimination, and treating either pathway as a guarantee is where teams get into trouble.

None of this is legal advice, it's engineering guidance about what the legal regimes expect of the systems you
build and operate, and the specifics of any regime should be confirmed with people whose job that is. For the
regimes themselves, see privacy compliance law.

The handle: write your team's custody charter, the full list above, in your own words, with the checkable
artifact named for each one, as a document your team could actually be held to.

This is lessons/L05 completing the list.

Part 6, Chain of Custody in Motion.

Data is at its most exposed while it's moving, and a migration you think of as "one operation" is, in reality, a
scatter event. A single SQL Server to Postgres migration incidentally produces: a dump file sitting on whoever ran
it's laptop or a shared drive, an unowned staging table nobody remembers to drop, an S3 object left with whatever
permissions the bucket defaulted to, a CSV someone pasted into a Slack thread to show a colleague the shape of the
data, and a stray file in someone's Downloads folder from when they opened the export to eyeball it. Every one of
these is a full fidelity copy of sensitive data, and none of them inherits any of the controls the original system
had, no access logging, no encryption guarantee, no retention schedule, often no owner at all once the person who
created it moves on to the next task.

The discipline against this scatter is an inventory habit: route every temporary artifact a migration produces
through one named, access controlled, encrypted staging area, never "wherever was convenient in the moment", and give every artifact an owner and a destruction deadline the instant it's created, not as an afterthought once
someone notices it's still there three weeks later.

The integrity technique set that governs the actual move deserves depth beyond what fits into the row count
example from Part 2, because at real scale it's the whole job. Row count comparison stays the backbone, with every
variance traced to an explicit, named transformation rule (a dedup step, a filter clause) and never left as an
unexplained gap. Checksums or hash totals, SHA 256 is the commonly used choice, computed over data blocks or over
the concatenation of key fields, catch corruption that preserves row counts but silently changes values. Aggregate
sums on every numeric column that matters, not just the obviously financial ones. Per column null rate checks
across the whole schema, not just the columns you suspect. A referential integrity re check on the target once
loading finishes, since foreign key relationships can silently break even when every individual table's row count
is correct. And business rule or calculated field validation, if a field is derived (an age from a birthdate, a
total from line items), recompute it independently on the target side and compare, rather than trusting that the
migration logic that produced it was correct.

checksum comparison, key field concatenation, run identically
against source and target and diff the two hash values
SELECT md5(string agg(claim id:text ' ' amount:text, ',' ORDER BY claim id))
FROM claims;

pg dump to a retained, owned artifact rather than a bare pipe
pg dump Fc f /staging/claims 2026 08 05.dump mydb
restore into a scratch database for verification, never directly into production
pg restore d scratch verify /staging/claims 2026 08 05.dump

Two phase validation is the norm at any real scale: continuous checks during the move, live row counts as
batches complete, schema drift detection if the source schema changes mid migration, incremental checksums per
batch, and an all or nothing commit or rollback per batch rather than partial application, plus a full
reconciliation pass once the whole move is declared done. Automation is not optional once you're past a handful of
tables: manual reconciliation neither scales to real volume nor stays honest under time pressure, and a checklist
someone is supposed to run by hand every time is a checklist that gets skipped the one time it matters most.

The handle for this rung: produce an actual movement record for a real transfer you run, every temporary
artifact it created, who owns each one, and a timestamped confirmation that each was destroyed on schedule. The
mechanics of running the migration itself, the runbook, the tooling, the environment sequencing, belong to
processes/data migration safety; this rung owns the auditable
record of everywhere the data went and everywhere it stopped existing, not the runbook that got it there.

This is lessons/L06 chain of custody in motion.

Part 7, Secret Custody: The Keys Are Data Too.

The source teaching's final line names this directly: "how secret custody is handled." A production credential is
itself sensitive data, arguably more sensitive than any single row it unlocks, because it unlocks all of them, and it deserves the same custody discipline as the data behind it, not a lesser one. This rung is about the
posture you hold toward secrets; the mechanics of where and how they're stored belong to
secrets management.

The posture, stated plainly: a production credential should never come to rest anywhere on your laptop. Not in a
file. Not in a saved connection profile in a database GUI client. Not sitting in your shell history because
you typed it inline on a command line. Not in a note synced by a password manager "just for convenience." The
correct shape is checked out for a specific task, scoped to that task's actual needs, and expiring on its own
without you having to remember to revoke it.

Rotation deserves to be a calendar routine, not an emergency response you only perform after a leak is discovered.
An organization that has only ever rotated credentials during an incident has never actually proven its rotation
path works, and the worst possible time to discover a broken dependency on the old credential, some forgotten
cron job, some service nobody remembers still using it, is in the middle of responding to an active breach, when
you're already under pressure and every additional surprise costs more than it would have on an ordinary Tuesday.

The single correction worth stating hard, because it's the most common and most consequential mistake in this
space: deleting a secret from git history does not invalidate it. Running BFG Repo Cleaner or
to scrub a leaked key out of history, then force pushing the cleaned history, removes the string from the repo.
It does nothing whatsoever to the credential itself, which remains fully valid at whatever system issued it, and
which is already sitting in the local clone of everyone who pulled the repo before the cleanup, and possibly
already scraped by an automated bot if the repo was ever public even briefly. History scrubbing is invisible to
the actual holder of the leaked credential. The correct order of operations is: rotate first, revoke the old
value at the issuing system, reissue a new one, and confirm the old value genuinely no longer authenticates
anything, and clean up the git history second, as tidiness, not as the fix.

The real tooling stack in current practice, worth knowing by name rather than reinventing: Gitleaks, run as a
pre commit hook and again in CI, catches secrets before they land and again before they merge. TruffleHog does
verified scanning across full git history, not just the current tree, and confirms whether a found string is
actually a live credential rather than a false positive. GitHub's native secret scanning runs at the platform
layer on public repos for free, and for a defined set of registered token types, partners with the issuing service
to auto revoke a leaked credential the moment it's detected. GitGuardian sits a layer above these for enterprise
governance, dashboards, incident workflow, audit trail, appropriate where a regulated organization needs to show
its process, not just run the scan.

The scale of the problem is worth knowing as calibration: GitGuardian's 2026 report put roughly 29 million
hardcoded secrets pushed to public GitHub in 2025 alone, a 34% increase year over year, and found that 64% of
secrets confirmed valid back in 2022 were still unrevoked when checked again. That second number is the tell:
the gap in most organizations isn't detection, scanning tools are mature and widely deployed, it's rotation.
Finding a leaked secret and not actually revoking it is worse than not looking, because it creates a false sense
the problem was handled.

The handle for this rung: run an actual secret custody drill that ends in a real, timed rotation you perform, not a tabletop discussion of what you'd do, the actual sequence, timed, so you know how long it takes and that it
works.

This is lessons/L07 secret custody.

Part 8, Non Production Data: The Hardest Habit to Fix.

Of everything in this guide, the single most normalized bad practice across the industry is a production copy
sitting in a staging environment. It's so common it barely registers as a decision anymore, someone needed
realistic test data, production data was realistic, so a snapshot got copied over, and nobody has revisited that
choice since. The problem is that lower environments carry a fraction of production's controls while holding the
same records: weaker authentication, far broader developer access (often the whole team, rather than a scoped
few), looser network exposure, thinner or absent monitoring, snapshots that live far longer than anyone intended,
and, the quiet part, essentially nobody actually reading the audit log on a staging database, because nobody
thinks anything sensitive is supposed to be there.

The legal hooks are direct rather than abstract. GDPR Article 5's minimization principle and Article 25's
protection by design and by default both point the same direction: don't hold more personal data, in more places,
with weaker controls, than the purpose actually requires, and a staging environment used for testing has a
narrower purpose than production does. Regulators have published specifically on this pattern; Spain's AEPD, for
instance, has written about breaches originating in dev and pre production environments as a recognized category,
not a hypothetical. The standard framing worth adopting as a norm: test environments should not contain unmasked
personal data from real users, full stop, and where real data genuinely must be used for realism, it gets masked
or pseudonymised, subsetted to reduce volume, and the reason for using it at all gets written down rather than
assumed.

The technique set, matched to the right situation rather than applied interchangeably, because they solve
different problems:

Masking substitutes realistic looking fake values, names, emails, account numbers, irreversibly. It's the
right default for non production, specifically because non production isn't meant to be reversed back to the real
values; if you needed the real value back, masking was the wrong tool.

Tokenisation replaces an identifier with a token that can be mapped back to the real value through a vault,
given the right access. It's the standard approach for payment card numbers and other high value identifiers, and
it's the basis for PCI scope reduction: a system that only ever holds tokens, with no ability to de tokenise and
no ability to reach the actual cardholder data environment, can be considered outside PCI scope entirely, which
is a meaningful operational win if you can architect for it.

Synthetic data generation produces statistically representative fake datasets from scratch, used where even
masked real data still carries too much residual risk to be comfortable, increasingly the answer specifically for
data used to train models, where masked but still structurally real data can leak patterns a synthetic dataset
wouldn't.

Subsetting reduces the volume of what's copied, independent of how sensitive any individual row is, and it's
worth naming as its own minimization control, because it's the step teams skip most often. Masking every column
correctly on a full production sized copy still leaves you holding a full production sized copy; cutting the
volume down to what testing actually needs is a control in its own right, not a nice to have on top of masking.

Real vendors exist in this space and are worth knowing as evidence the category is mature, not as an endorsement
of specific feature claims: Tonic.ai, DATPROF, Broadcom's Test Data Manager, and Synthesized all offer some
combination of masking, synthetic generation, and subsetting aimed at this problem. What each one specifically
supports is worth checking against current first party documentation rather than assumed from a guide.

Two corrections worth holding as current, not settled a decade ago: masking alone, without subsetting or a
documented justification, is no longer treated as sufficient on its own for a non production copy, minimization
of volume is expected alongside minimization of sensitivity. And "shadow data", personal information or payment
card numbers leaking into places nobody scoped for them: application logs, analytics tables, backup files, old
non production copies that predate the current masking policy, is an active, ongoing gap that a once a year
point in time scope review does not close. PCI DSS 4.0.1 explicitly requires ongoing scope validation rather than
a single annual snapshot, with the fuller set of requirements phasing in through 2025 and 2026.

The handle: prove it with an actual query. Pick a lower environment you have access to and write the query that
would tell you whether it currently holds real, unmasked personal data, then run it. Cross link:
test data management for the broader discipline of managing test data as its
own category, and environments for how environment boundaries are supposed to hold.

This is lessons/L08 non production data.

Part 9, When It Goes Wrong: Exceeding Your Custody.

Every principle so far has been about the careful case, the migration you plan properly, the credential you scope
correctly. This rung is about the moment that actually defines whether your custody discipline is real: the
twenty minutes after you realize you ran the update against production instead of staging, or the export landed in
the wrong bucket, or a credential got pasted into the wrong window and is now sitting in a chat log somewhere.

Recognition comes first, and it's worth being honest that exceeding your custody isn't always the loud, obvious
version. You have exceeded your custody the moment you've touched data you weren't authorized to touch, or touched
authorized data in a way or a volume you didn't intend, and the quiet versions count exactly as much as the loud
ones: a query returning more rows than expected that you kept scrolling anyway, an export landing in a bucket with
looser permissions than you realized, a credential typed into the wrong window and now sitting in scrollback
somewhere you don't control.

Containment comes second, and it has a specific, disciplined shape: stop what you're doing, preserve the current
state exactly as it is, and do not start "fixing" things on your own before anyone else is involved. This feels
backwards in the moment, every instinct says to quietly undo the mistake as fast as possible before anyone
notices. Resist it, because uncoordinated remediation destroys the evidence an actual incident investigation needs
to scope what happened: the access logs that would establish exactly what was and wasn't read, the state of the
system at the moment of the mistake, the sequence of what happened before anyone started "helping." A well meaning
quiet fix can make it structurally impossible to later prove the incident was smaller than it might have been.

The bright line, stated as plainly as this guide states anything: containment is not cover up. Quietly
restoring the correct state and simply not mentioning what happened turns an honest mistake into misconduct,
because the organization may be sitting on legal notification obligations that rest on facts only you currently
hold, and in several regimes, a clock is already running from the moment the mistake occurred, whether or not
anyone but you knows about it yet.

Multiple clocks can be running simultaneously, and it's worth knowing the actual numbers rather than a vague sense
that "there's some deadline." GDPR requires notification to the relevant supervisory authority without undue
delay, and where feasible, no later than 72 hours from the point the organization becomes aware of a qualifying
breach. HIPAA gives a 60 day window from discovery for notifying affected individuals, though that can be extended
by a law enforcement delay request or tightened by stricter state law. All 50 US states carry their own breach
notification statutes with their own deadlines, the specifics vary and change often enough that this guide won't
enumerate them, but California's move to a fixed 30 calendar day deadline effective January 1, 2026 is a useful
example of the general trend: regulators are moving toward fixed clocks rather than the older, vaguer "most
expedient time possible" language. The practical rule that follows from several regimes potentially applying to
the same incident at once: work to the shortest applicable deadline, because that's the one that actually binds
you, and that rule is impossible to honor if the one engineer who knows what happened decides to sit on it.

None of this is legal advice, the exact obligations in any specific situation need a lawyer and the specific
facts, and this guide is deliberately not asserting precise trigger thresholds or the full 50 state landscape. What
it can teach honestly is the operative posture: report immediately, let people with the authority to make the
notification call actually make it, and don't be the reason the clock started running before anyone who could act
on it knew.

The cultural precondition underneath all of this, worth naming because it's the thing that actually determines
whether the honest version happens: early, honest reporting of a mistake only happens on a team where reporting a
mistake is survivable. If the organizational response to "I think I just ran this against the wrong environment"
is blame and punishment, the rational individual response next time is to quietly try to fix it and hope nobody
notices, and that's precisely the outcome this whole principle exists to prevent. The teams that actually catch
incidents early are the ones where the first instinct, trained by experience, is "I need to say something right
now," not "I need to see if I can make this go away first." Cross link:
incident response for how the response process itself runs once an incident is
formally declared, this rung is specifically about the moment before that: recognizing you're in one, and
choosing to say so.

The handle: write your own disclosure trigger list before you're in the moment that needs it, the specific
conditions under which you'd stop and say something immediately, and actually rehearse the first sentence you'd
say. The sentence is harder to produce in the moment than it sounds; rehearsing it once, calmly, makes it far more
likely you say it at all when it's not calm.

This is lessons/L09 when it goes wrong.

Part 10, Building a Custody Culture.

Every principle in this guide, held only in one senior engineer's head, is a single point of failure, true even
of the engineer whose words opened this whole guide. Practices survive turnover and scale past the handful of
people you happened to train personally only once they're written down in a form specific enough to be checked,
rather than as a vague cultural feeling. "Be careful with production" checks nothing. "The undo script is pasted
into the ticket," "the row counts are recorded," "the credential used was scoped and time bounded," "no unmasked
production data left the production boundary", each is a yes/no question a reviewer can actually answer by
looking.

The real leverage move is pushing as many of these as possible out of culture and into automation, because
automation stops depending on anyone remembering, under deadline pressure, at 6pm on a Friday, to do the right
thing. Secret scanning in CI catches the leaked credential whether or not the engineer who committed it was
thinking about custody in that moment. A non production sensitivity scan that fails the build if it finds
unmasked real data removes the decision from any individual's judgment entirely. A migration tool that refuses to
run without a rollback file present makes "I didn't write the undo" a build failure instead of a bad habit.
Credentials that expire on their own remove the need for anyone to remember to revoke them. Whatever can't be
automated yet still belongs somewhere checkable, a review template, a design doc section that has to be filled
in before sign off, rather than left as an unwritten expectation everyone's supposed to intuit.

Teaching this to juniors is installing reflexes, not transferring facts. Count before you delete. LIMIT before
you scan a table you don't fully trust yourself with yet. Write the undo before you run the do. Never a shared
login, ever, for anything. Never a production dump sitting on a personal laptop. Tell someone immediately the
moment something looks wrong. These become automatic the same way any reflex does: by watching someone senior
actually perform the discipline visibly, and, this is the part that matters, especially when it's
inconvenient, because juniors calibrate their own future behavior on what they watch seniors actually do under
real pressure, not on what the seniors say they'd do in the abstract. A senior who talks about careful custody and
then visibly cuts corners the one time a deadline is tight has just taught the more durable lesson, and it's the
wrong one.

The pre flight custody review deserves to be a real artifact rather than an implicit assumption: a written
checklist someone actually walks through before being handed production credentials for the first time, ending in
a recorded decision, granted, granted with conditions, or not yet, rather than an unspoken "they seem
responsible, give them access." This is the practical, concrete form of the idea from Part 1: custody is earned,
and a pre flight review is the moment that earning becomes visible and documented rather than assumed.

And finally, holding the line, because every principle here will, at some point, cost something real, and the
test of whether it's actually a principle or just a nice idea is whether it survives contact with a deadline. The
release where masking the staging refresh properly costs two extra days the team doesn't feel it has. The outage
at 2am where the fastest fix is a hand typed UPDATE against production, skipping every rung of the blast radius
ladder because there's no time. The discipline in that moment isn't a flat refusal, a blanket "no" with no
alternative is abdication, not leadership. It's arguing the point credibly: naming a concrete, genuinely safer
alternative, and being honest about what it costs, rather than pretending the safer path is free. The person whose
account balance is sitting in that table did not consent to your deadline. Cross link: engineering safely and
risk management for the broader discipline this sits inside, and
engineering communication, code review, and
design docs adrs for where these checkable commitments actually get written down
and enforced day to day.

This is lessons/L10 building a custody culture.

The Creed, the full principle set, in one place.

This is the recitable version: everything above, compressed to a list you could actually run through in your head
in the minute before you touch a production credential.
Access is not trust. I am handed a credential once; I earn the right to keep it every time I use it.
I never destroy the source. Copy, then verify, independently, not by trusting that a job didn't crash, and only then remove, later, deliberately.
Every operation I run is reversible, and I can state the exact undo before I run the do, or I don't run it.
I manage blast radius, count, look, trial small inside a transaction, then batch with a throttle and a
stop condition, every time, especially when I'm in a hurry.
I take the least data the task requires, named explicitly, never a bare against anything
sensitive.
Every row I move carries its provenance, where it came from, who moved it, when, with what script.
Non production never gets real, unmasked data by default, masked, subsetted, and justified if it must.
Nothing changes silently, it's in a reviewed file or a script with a logged row count, never a bare
hand typed statement against something that matters.
Every action is attributable to a named person, never a shared login.
Retention and deletion are written down and enforced, including backups, exports, logs, and analytics
copies.
The purpose I'm using data for is the purpose it was collected for, or I have a separate basis for the
new use.
Encryption covers everything, including the temporary copy I made an hour ago and might forget about.
A vendor holding my organization's data doesn't make it not my custody anymore.
Deletion has to reach every denormalized copy and search index, not just the system of record.
Pseudonymised is not anonymised, it's still personal data, still fully in scope, until it's genuinely
irreversible.
De identification reduces risk; it does not eliminate it, under either HIPAA pathway.
The secret is data too, never at rest on my laptop, rotated on a schedule, and I know that scrubbing git
history does nothing to a credential that's already been rotated.
When something goes wrong, I stop, I preserve state, and I say so immediately, containment is not
cover up, and the clock that matters may already be running whether or not I've said anything yet.
I write these down in checkable form so they survive without me, and I hold them visibly, especially when
it's inconvenient, because that's the only time holding them actually means anything.

None of this is legal advice. It's the operating discipline underneath legal compliance, the practice that makes
the compliance real rather than theoretical. For the legal regimes themselves, the specific mechanics of a safe
migration, and the storage discipline behind secrets, see
privacy compliance law,
processes/data migration safety, and
secrets management, this guide was the ethic and the discipline; those are
the mechanics.


Part 5. Custody Is Earned Not Granted.

Custody Is Earned, Not Granted.
Access is a row in an IAM policy. Trust is an inference someone drew from a track record. They are not the same thing, and confusing them is how careful engineers do careless things.

Tier: Beginner
Lesson handle: L01 custody is earned not granted

TL;DR.

Someone gave you a credential to a production database. What they actually gave you was a bet: a bet that your judgment, when nobody is watching, will match the judgment you showed when they were. Custody is the discipline of making that bet correct every single time, including, especially, the times it would be easy not to. This lesson draws the line between "I have access" and "I hold custody," names the duty of care that applies when nobody is looking, and reframes access itself: not a reward for seniority, but a liability you accept on someone else's behalf.

Intuition.

Think about the difference between being handed a house key and being trusted with a house key.

A landlord gives every tenant a key. That's access, a mechanical fact, a row in a system. But when a neighbor gives you their key while they're on vacation and says "just to water the plants," something else has happened. Nobody re keyed the lock to make that possible. They looked at how you've behaved, do you show up when you say you will, do you mention it when something's off, do you resist the urge to snoop, and they extrapolated. The key is identical. What it represents is not.

Production credentials work the same way. The GRANT statement or IAM policy that gives you SELECT on the patients table is mechanically indistinguishable from any other grant in the system. But somebody, a manager, a security team, an app owner, decided you were the kind of engineer who wouldn't misuse it, and that decision is renewable or revocable based on what you actually do. The credential is the key. Custody is whether you deserve to keep being handed one.

This matters because engineers routinely conflate the two. "I have prod access" gets treated as a settled, permanent fact, like a certification. It isn't. It's closer to a reference that gets checked continuously, by an audience that is mostly not watching in real time and is relying entirely on the fact that you know they aren't.

What's actually happening.

Two different things are commonly bundled under the word "access," and this guide is only interested in the second one:
Access is a technical grant. A row in an IAM policy, a database role, a VPN group membership. It is binary, mechanical, and revocable in seconds. It answers the question "can this credential execute this operation."
Custody is a standing, revisable judgment other people make about you, based on your behavior, that determines whether continuing to hold that access is safe. It answers the question "should this person still hold this credential."

The gap between the two is where almost everything in this guide lives. A person can have access and not have custody, a departing employee whose account hasn't been deprovisioned yet has access; nobody would say they still hold custody of the data. Conversely, custody without the matching access is just. trustworthiness with nothing to point at yet, which is the normal state of a new hire's first week.

The reason this distinction needs its own lesson, rather than being assumed, is that access is loud and custody is silent. The access grant shows up in a ticket, an onboarding doc, a Slack message from IT. Custody shows up nowhere, there's no dashboard for "is Ben still the kind of engineer who shouldn't have this." It is inferred, continuously, from an absence of bad signals, and it can be spent down by a single visible lapse far faster than it was built up. You don't get a notification when your custody balance drops. You find out when the access gets revoked, or worse, when it doesn't get revoked and something goes wrong anyway.

The telehealth case makes this concrete. A row in a patient encounters table is not an abstract "record", it is the fact that a named, real person saw a named, real clinician on a specific date, possibly for a condition they have told no one else about. The SELECT you're capable of running is not a performance concern; it's a decision about whether that fact stays confined to the people who need to know it. In wealth management the same shape recurs with different content: a row is somebody's net worth, their beneficiaries, their divorce settlement, the college fund for a child whose name is right there in the dependents column. In both domains the schema is boring, some varchars, a date, a foreign key, and the thing behind the schema is a person's life, exposed to whoever holds the key at that moment. That person did not consent to you specifically; they consented to "the organization," and the organization is, at the exact instant you run a query, you.

The principle, stated precisely.

Custody is a continuously re earned standing to hold a credential you did not create the need for, exercised at the narrowest scope and for the shortest time the task requires, not a permanent attribute conferred once at grant time.

What this rules out, concretely:
Treating "I was granted prod access eighteen months ago" as evidence you should still have it today, absent any recent review.
Browsing data you have access to but no task requires you to look at, "since I'm in here anyway" is not a task.
when the ticket needed three columns from one row.
Screenshotting query results into Slack, even to a trusted teammate, even to explain a bug, a screenshot is an uncontrolled copy with none of the source system's access logging, retention policy, or audit trail.
Copying a database dump, an export, or even a handful of rows onto a personal laptop "to work on the plane", the laptop has none of the controls the production system has, and now the data has left the boundary the organization can actually defend.
Reasoning "nobody will know" as a factor in a decision. If "nobody will know" changes what you'd do, you've already identified the action as wrong; the visibility was never the variable that should have decided it.

The duty of care implied here isn't a checklist item, it's closer to how a fiduciary is supposed to behave: acting in the interest of the person whose data it is, especially in the moments where they have no way to check whether you did.

The workflow (copy this).

Before touching any credential that gives you access to sensitive data, run this sequence, it takes under a minute and it is the entire discipline in miniature:

If step 2 or step 3 makes you uncomfortable, if the honest answer is "broader than the task" or "indefinitely", that discomfort is the signal working correctly. It means the access you're about to use is wider than the custody you can currently justify holding.

How you prove you held it.

A principle nobody can check is decoration. Here is the checkable version of "I only looked at what the task needed":
The query log matches the ticket. For any system with query/audit logging (Postgres log statement, SQL Server Extended Events, Mongo's auditLog), the queries you ran during a task should be explainable line by line by someone reading the ticket, with no query that reaches beyond its stated columns or row scope. A reviewer, or you, six months later, should be able to hold the ticket in one hand and the audit log in the other and see them agree.
The "who read this record" question has an answer. If someone asks "who looked at this patient's chart last month," the honest test of your custody discipline is whether that question is answerable at all, and whether your name appears in it only for reasons a ticket would justify.
No unlogged copies exist. A clean sweep of your own laptop, Downloads folder, and Slack DMs for exports, dumps, or screenshots of sensitive data should turn up nothing. If it turns up something, that's a finding to raise, not to quietly delete, see L09 on what to do once you've noticed you've exceeded custody.

Produce the artifact.

Write a one page custody statement for a system you already have access to today, something you actually touch, not a hypothetical.

Cover, in your own words, in roughly one paragraph each:
What you have access to and why. Name the system, the scope of the grant (table, schema, whole instance), and the task it was originally granted for.
What you actually use it for, in practice. Be honest about drift, most people's real usage is narrower or, worse, occasionally broader than the original justification.
What the narrowest version of this access would look like. If you were re granted only exactly what your last 90 days of real usage required, what would that grant say?
What "gone wrong" would look like and how you'd know. If you exceeded this custody tomorrow, what's the first signal, to you or to someone else, that it happened?

Then take it to the person who granted you the access, your manager, the platform team, whoever owns the system, and ask them to correct it. Not to approve it: to correct it. The point of the exercise is that their picture of what you need and your picture of what you actually use are probably not identical, and the gap between the two is exactly the surface this whole guide is about narrowing.

Pitfalls.
Mistaking seniority for standing custody. "I've been doing this for ten years" is not an argument for broader access; it's an argument for narrower access exercised more precisely, because you've had more time to learn exactly what a task requires.
Treating a one time security training as the custody grant. Compliance training establishes that you were told the rules. It does not establish that you've behaved consistently with them since. The two get conflated constantly because both produce a checkbox.
Believing "I would never" is a control. It's a character claim, not a system control, and it's exactly the claim every engineer who has ever caused an incident would have made the day before.
Assuming private/incognito behavior only matters for illegal acts. Poking around a patient record you're curious about, with zero intent to misuse it, is still a custody violation, the harm model is exposure, not malice.

Common misconception.
"I have access to it, so it's fine for me to look."

Access answers can. Custody answers should, and the answer to should is almost always narrower than the answer to can, that gap is deliberate, not a bug in the permission system. The IAM policy is a blunt instrument that grants at the level of tables and roles because scoping it to "only the rows relevant to your current ticket" isn't mechanically enforceable in most systems. Custody is you supplying, by discipline, the precision the access control system can't.
"Nobody's going to check a single query."

Maybe not this one. But the standard you hold yourself to on the query nobody will check is the actual measure of your custody, the query someone will check was never the hard case.

Check yourself.
Your manager says "you've had prod read access for two years, you're fine." Is that a custody statement or an access statement, and why does the difference matter?

It's an access statement, it describes a grant that has persisted, not a judgment about whether your recent behavior still justifies it. Custody would sound like "your query logs over the last quarter show you only ever touched what your tickets needed." The difference matters because access can go stale (broader than current need, unreviewed) while everyone assumes it's still backed by earned trust.
A teammate asks you to paste a query result, three rows from the patients table, into Slack so they can see the shape of the bug. What's wrong with doing this, and what should you do instead?

A Slack paste is an uncontrolled copy: no access logging, no retention policy, no audit trail, and it now lives on every device where that channel is synced, indefinitely, outside the system that was built to protect it. Instead, mask or redact the identifying fields before sharing, share row shape (column names, types, a masked sample) rather than real values, or grant the teammate temporary access to look themselves under their own logged session.
Why is "I would never misuse this" not a satisfying answer when someone asks why you should keep a broad grant?

It's an unfalsifiable character claim, not a checkable control, every person who ever has misused access, including through simple carelessness rather than malice, would have said the same thing beforehand. Custody has to be demonstrated through checkable practice (query logs matching tickets, narrow grants, no residue), not asserted through self assessment.
You're pulled into an incident at 11pm and need to look at a customer's account to debug it, using access broader than your normal role. You fix it and go to bed. What's missing from this picture?

Two things: the access should have been time bounded and scoped to the incident (checked out, not standing), and there should be a record, even a brief one, of what was looked at and why, so the custody trail exists independent of your memory of the night. "I fixed it and moved on" without a trace is indistinguishable, from the outside, from an unexplained access event.
What's the difference between "the narrowest access for the task" and "the narrowest access you were granted"?

The grant is usually wider than any single task needs, a role might allow reading a whole table when one ticket only needs one row and three columns. "Narrowest for the task" means voluntarily constraining yourself to less than what the grant technically permits, every time, rather than treating the outer edge of the grant as the default behavior.
Someone says "we did a security review last year and I passed, so my custody is established." What's the gap in this reasoning?

A review is a point in time check; custody is a continuously re earned standing based on ongoing behavior, not a certificate that persists until the next scheduled review. A year of unreviewed activity in between is exactly the window where drift, broader queries, more copies, more casual habits, tends to accumulate unnoticed.

Terms used.

See./dictionary.md for definitions of: custody, access grant, blast radius, audit log, credential, scope.

Going deeper./data privacy pii lifecycle/ index.md, what counts as PII and how it moves through its lifecycle (this guide assumes that vocabulary rather than teaching it)./privacy compliance law/ index.md, the legal regimes (HIPAA, GDPR, state law) that sit behind the practices this guide teaches./L02 never destroy the source.md, the first concrete principle: copy then verify, never move./L05 completing the list.md, the full checklist of custody commitments this lesson sets up


Part 6. Never Destroy The Source.

The First Principle: Never Destroy the Source.
A MOVE is a COPY and a DELETE welded together so tightly you can't inspect the seam. Pull them apart, and the gap between them is where safety lives.

Tier: Novice
Lesson handle: data custody/lessons/L02 never destroy the source.md

TL;DR.

Never move data, copy it, verify the copy independently, and delete the source later, on a different day, gated on a verification artifact a second person could sign off on. "The job didn't throw" is not verification. Real verification means someone measured both sides and can point at the measurement.

Intuition.

Think about how you'd feel handing a friend the only copy of an irreplaceable photo album to scan. You wouldn't say "here, mail me the album, and once the scans are in your inbox, throw the album out." You'd say "scan it, send me the scans, let me open every one and count them against what's in the album, and then you can recycle it." The interval between the scan and the recycling is the whole point. It's the window where a mistake is still just a mistake, not a loss.

Database migrations get treated with less care than a photo album, constantly., ETL jobs, mongodump/mongorestore, a script that reads rows from SQL Server and writes them to Postgres, all of it happens under time pressure, and the fastest looking path is always the one that deletes the source as soon as the write succeeds, because "it obviously worked." Deleting the source at that moment converts every latent bug in your transfer logic, a truncated string, a silently coerced NULL, a timezone shift, a decimal that lost two digits of precision, from "an annoying thing to fix" into "permanently, unrecoverably gone." The principle in this lesson exists to make sure that conversion never happens by accident.

What's actually happening.

A MOVE operation, whether it's a literal MOVE/RENAME, or the informal pattern of "copy the rows, then TRUNCATE the source table", fuses two logically separate actions: copy and delete. Fusing them removes your only chance to inspect the state in between. If the copy was subtly wrong, you find out only after the source is gone, at which point "subtly wrong" has become "permanently wrong."

Splitting COPY and DELETE into two operations, separated by time, buys you the one thing that matters: a window in which both copies exist and disagreement between them is still detectable. While both copies are live, any mismatch, a row count off by nine, a checksum that doesn't match, a column that's suddenly 40% NULL, is just information. The moment the source is gone, the same mismatch is an unanswerable question.

This is not a call for infinite caution or hoarding every table forever. It's a call for a specific, deliberate delay, gated on a specific, deliberate check.

The principle, stated precisely.

The commitment: I will not remove data from its source location until an independent verification artifact exists, one built by measuring both the source and the target, that a second person could review and agree with.

What this rules out, explicitly:
Any script or migration job that deletes, truncates, or drops the source as its last automated step, with no human gate in between.
Treating "the ETL job exited 0" or "the migration tool reported success" as verification. Exit code 0 means the process didn't throw an unhandled exception. It says nothing about whether the data that arrived is the data that left.
Streaming a transfer directly from source to target with no retained intermediate artifact (e.g., piping mysqldump straight into a restore command over a network socket, with nothing written to disk). If the pipe breaks, drops rows, or corrupts data mid stream, you have no artifact to compare against and no way to re run the exact transfer that happened.
Deleting the source "later" where "later" means "whenever I remember" rather than a scheduled step gated on a verification artifact existing.
UPDATE in place or DELETE after read patterns that consume the source as they go, so a bug discovered at row 40,000 has already destroyed rows 1 through 39,999 of the source.

The workflow (copy this).

Three separately runnable steps. Each one should be a thing you could stop after, walk away from, and resume the next day without having lost anything.

Step 1, Copy. Move data into the target without touching the source. Prefer forms that leave a durable, inspectable trace over forms that stream and discard.

For SQL Server becomes Postgres, the same shape applies: export to a retained intermediate (BCP file, CSV, or a staging table) rather than a live cross database link that both reads and can accidentally trigger a cleanup job on the source side.

Step 2, Verify. Covered in depth in the next section. This step produces an artifact, a file, a query result set saved somewhere, a comment on the ticket, not just a feeling that it probably worked.

Step 3, Remove, later, on a different day, gated on the artifact. The deletion of the source is its own change, ideally its own ticket, that references the verification artifact from Step 2 and cannot proceed without it existing. "Later" should mean a scheduled, deliberate step, not an automatic tail end of the same job that did the copy.

The copy and the removal are separated by a verification artifact and, ideally, a day, that gap is the whole point of the principle.

How you prove you held it.

A principle nobody can check is decoration. Here is what "verified" means in enforceable terms, and what "the job said success" actually tells you, which is almost nothing:
"The job said success" means the process did not throw an unhandled exception. It does not mean the right rows arrived, that they arrived with the right values, or that none were silently dropped, duplicated, or coerced into something else. A job can report success while having written zero rows, or while having truncated every VARCHAR column at 255 characters, or while having quietly turned every NULL amount into.

Real verification is independent measurement of both sides, producing an artifact:
Row counts, per table and per partition, with every variance named. Not just on each side, count within each meaningful partition (per tenant, per date range, per status) so an aggregate match doesn't hide a partition that's off by exactly the amount another partition is over by. Any variance must be traced to a specific, named transformation rule (a documented dedup step, a filter on ), never left as "close enough."
Checksums over key fields. A SHA 256 (or similar) computed over a canonicalized concatenation of the row's key columns on each side, compared per row or aggregated. Catches transposition and encoding issues that a raw count would never surface.
Aggregate sums on numeric/money columns. If claims.amount cents sums to a different total on the target than the source, you have a truncation, a rounding, or a duplication bug, and you want to know that while the source still exists to re derive the correct number from.
Per column null rate comparison. A silently failed type coercion (a date parse that swallowed errors, a foreign key join that didn't match) shows up as a column that was 2% NULL in the source suddenly being 40% NULL in the target, and nothing else about the migration will surface that on its own.
Referential integrity on the target. Confirm foreign keys resolve, a claims.patient id that no longer finds a patients.id is invisible in a row count but is a real data loss event for anyone querying the target later.
End to end spot checks of known records. Pick a handful of records you can describe from memory or from a support ticket, a specific claim number, a specific account, and manually confirm every field matches between source and target. Automated checks catch systematic errors; spot checks catch the one weird row that the automated checks weren't built to notice.

The rule, stated as a gate: nothing is deleted from the source until an artifact combining 1, 6 exists somewhere durable, a file, a ticket comment, a saved query result, and a second person, not just the person who ran the migration, has looked at it and agrees it says what it appears to say.

Produce the artifact.

A minimal but real artifact is a short markdown or text file, checked into the migration ticket, that looks like this:

That file, not the migration job's exit code, is what gates Step 3.

Pitfalls.
Treating a streamed pipe as a copy. If your "copy" is or an ETL tool with "sync" mode and no retained intermediate, a mid stream failure leaves you with neither a complete source side artifact nor a complete target, and no way to know which rows made it. Retain the intermediate file.
Verifying against the wrong baseline. If you compute your target checksum from the same buggy transform that computed the target data, you'll get a matching checksum for wrong data. Verification queries should run independently against the raw source, not through the migration code path.
Letting "later" mean "never scheduled." A source table that was supposed to be deleted "after we verify" and is still sitting there eight months later isn't caution, it's an unmanaged extra copy of sensitive data with none of the deletion discipline it was promised. Schedule the deletion as its own dated step once the artifact exists.
Skipping partition level counts because the aggregate matched. Aggregates can match by coincidence when one partition is missing rows another partition duplicated. Always check the granularity where a real transformation rule (like a tenant filter) would actually show up.
Confusing "the storage cost of keeping both copies" with "the cost of losing one." Storage is cheap and bounded. Irrecoverable loss of production data, PHI, financial records, is neither. When the two costs get weighed against each other under deadline pressure, that comparison itself is the tell that a corner is about to be cut.

Common misconception.
"The migration tool has built in validation, so I don't need to run my own checks."

Most tool provided "validation" confirms that the tool completed its own internal steps without erroring, it is the same category of signal as "the job said success." It rarely does independent, orthogonal measurement against both source and target using logic separate from the transfer logic itself. Treat tool reported validation as a nice to have, not a replacement for the checks in this lesson.
"We took a backup before we started, so deleting the source right after the copy is fine, we can always restore."

A backup you haven't tested restoring is a hypothesis, not a safety net (see L03). Even a good backup restores you to before the migration, not to a verified, working target you can compare against, it doesn't tell you whether today's copy was correct, it just rewinds the clock. That's a materially weaker guarantee than a verification artifact plus a live source you can still query.

Check yourself.
A colleague says the migration script returned exit code 0 and asks if it's safe to drop the source table. What do you tell them?

Exit code 0 only means the process didn't throw. It says nothing about row counts, sums, null rates, or whether the right data actually arrived. Ask for the verification artifact, independent counts and checksums on both sides, before any deletion is authorized.
Why does verification need to happen per partition (e.g., per tenant) rather than just as a single aggregate count?

Aggregate counts can match by coincidence, one partition missing rows can offset another partition that duplicated rows. Per partition counts catch mismatches that cancel out in the aggregate.
You piped pg dump directly into psql on the target with no intermediate file, and the connection dropped partway through. What's the problem with this setup, independent of the drop itself?

With no retained intermediate artifact, there's nothing to verify against and nothing to safely re run, you don't know which rows made it across, and you have no durable file to checksum or replay. The fix is dumping to a retained file first, then loading from that file.
A column that was 2% NULL in the source is 35% NULL in the target, but the row counts match exactly. What likely happened, and would a row count check alone have caught it?

Likely a silently failed transform on that specific column, a date parse or a join that didn't match for many rows, writing NULL instead of erroring. Row counts alone would not catch this; it requires a per column null rate comparison.
Why is "we have a backup" not equivalent to "we verified the migration"?

A backup restores you to the state before the migration, and only if it has actually been tested, it says nothing about whether the migration's output is correct. Verification is an independent measurement of the migration's actual result; a backup is just a rewind option.
Someone wants to add the source table deletion as the last automated step of the migration script itself, right after the copy succeeds. What's wrong with that design, and what should it look like instead?

It fuses copy and delete back together, removing the inspection window the whole principle depends on, and it gates deletion on "the script didn't throw" rather than on a reviewed verification artifact. Deletion should be its own separately run, separately scheduled step that explicitly requires the artifact to exist and a second person's sign off first.

Terms used.

See./dictionary.md for definitions of: verification artifact, blast radius, staging area, checksum, referential integrity, PITR.

Going deeper.
L03, Every Operation Is Reversible, designing the undo before the do, and why an untested backup is a hypothesis.
L04, Manage Blast Radius, the containment side of custody: how much one mistake can touch.
L06, Chain of Custody in Motion, the integrity technique set (checksums, aggregate sums, two phase validation) applied across a full multi artifact transfer././processes/data migration safety/ index.md, the mechanics of running a safe migration end to end; this lesson owns the custody principle behind one of its steps, not the runbook itself././database migrations schema evolution/ index.md, schema change as its own discipline, distinct from data custody.


Part 7. Every Operation Is Reversible.

The Second Principle: Every Operation Is Reversible.
Reversibility is engineered before the operation runs, not discovered after it fails. If you can't write the undo, the operation isn't ready.

Tier: Novice
Lesson handle: L03 every operation is reversible

TL;DR.

Before you run anything against sensitive data, write the exact command sequence that undoes it, and paste that sequence into the ticket. "We have backups" is not an answer to "what do you run"; a backup you have never restored is a hypothesis about the past, not a plan for the next twenty minutes. Point in time recovery (PITR) is a real mechanism with real limits: know how long it takes and when it was last proven to work. Underneath the dramatic recovery machinery sit cheap daily habits, soft delete, append only correction rows, explicit transaction boundaries, and side table snapshots by primary key, that make most operations reversible without ever touching a backup at all.

Intuition.

Picture two engineers, both about to run an UPDATE against a claims table. The first has confirmed the row count, drafted the WHERE clause, and hit enter. The second has done the same thing, but before hitting enter they wrote down: "if this is wrong, I run." Both engineers might type identical UPDATE statements. Only one of them has actually finished the job.

That's the whole lesson. Reversibility isn't a property some operations happen to have, it's a decision you make before the operation runs, expressed as a second piece of code sitting next to the first. If nobody wrote the second piece of code, the first one isn't ready to ship, no matter how correct its WHERE clause looks.

This is L02's sibling principle. L02 said: don't destroy the source, so a disagreement between copies is still detectable. L03 says: for everything else, the update, the delete, the migration step that isn't a straightforward copy, design the exit before you take the entrance.

What's actually happening.

The failure mode this principle defends against isn't "the operation was wrong." Operations are sometimes wrong; that's expected of any process involving humans and production data. The failure mode is: the operation was wrong, and by the time anyone noticed, there was no clean way back, because "clean way back" was never designed, only assumed.

The assumption usually takes one of three forms, and all three are self deception dressed as competence:
"We have backups." True, probably. But a backup is a claim about a process, not a proof of one. Has anyone actually restored from it in the last quarter? Into what, in how long, and did the restored data match anything real? If the answer is "I assume so," you don't have a backup strategy, you have an unfalsified hypothesis sitting in object storage.
"I can always run the reverse query." Maybe. But can you write that reverse query right now, before the forward one runs? If you can't, that's diagnostic: it usually means the forward operation destroys information the reverse would need (the old value, the row that existed, the mapping from old ID to new). An operation whose undo you can't articulate in advance is an operation you don't yet understand well enough to run.
"It's just a small table, I'll fix it by hand if something's wrong." This is the same self deception at a smaller blast radius (see L04 for blast radius as its own principle), "I'll figure out the fix under pressure, with less information than I have now, while people are asking me what happened" is not a fix strategy, it's a hope.

The correcting move is the same in all three cases: the rollback is a deliverable, written at design time, verified before the forward operation runs, not improvised at incident time.

The principle, stated precisely.

Commitment: Before any operation touches sensitive data, its reversal exists as a specific, runnable procedure, written down, and where practical, tested, and that procedure is attached to the ticket alongside the operation itself.

What this rules out:
Running a mutating operation against production PII/PHI/financial data with no rollback script written, on the theory that "backups exist."
Treating "I could restore from the nightly snapshot" as equivalent to "I have a tested restore procedure with a known duration."
Irreversible operations (hard deletes, in place overwrites that discard the old value, DDL that drops columns) run directly against live data with no staging step, when a reversible equivalent (soft delete, corrections row, add then later drop) was available.
Treating a passing test suite or "the job didn't error" as evidence the operation is safe to leave un reversed (this is the same "the job said success" self deception named in L02, it means the process didn't throw, not that the result is correct).
A rollback script that exists only in someone's head or shell history, not in the ticket, not reviewed, not runnable by someone other than its author.

The workflow (copy this).

The undo is designed and written before the do; the transaction gives you one more inspection point after.

How you prove you held it.

The checkable artifact for this principle is the ticket itself, not your memory of having been careful. A ticket for any mutating operation against sensitive data should contain, before execution:
The forward statement (with the actual WHERE clause, not a paraphrase).
The reverse statement or restore procedure, naming the specific snapshot/table/backup ID it depends on.
The row count the forward operation is expected to touch (see L04 for the first habit that produces this number).
The answer to: "if this is wrong in an hour, what exactly do I run, and how long does that take?"
For anything relying on backup/PITR restore rather than an in database undo: the date the restore path was last actually exercised, and its measured duration.

A second person should be able to read the ticket and run the reversal without asking you anything. If they'd have to ask you something, the artifact isn't finished.

Produce the artifact.

Snapshot by primary key before a batch update (Postgres), so the undo is a join:

Soft delete, with the hard delete as a separate, later, boring job:

Append only / corrections row thinking, as financial ledgers actually do it:

PITR, honestly, with the tool that checks it without a full restore:

SQL Server also supports point in time recovery via a full plus log backup chain, but its specific mechanics weren't verified for this lesson, check current Microsoft documentation before relying on a specific command sequence rather than the general shape described here.

The restore drill, the thing that turns "we have backups" from a belief into a fact:

The point isn't the individual drill, it's that "how long does a restore take, and does it work" stops being a guess made during an incident and becomes a number you already have, dated, on file.

Pitfalls.
Writing the rollback after the forward operation, not before. By definition this means you ran something you didn't yet know how to undo. If you only wrote the reverse once the forward one was already committed, you got lucky, not disciplined.
A rollback that depends on a backup you've never restored. This is "we have backups" wearing a lab coat. Cite the last actual restore date or the rollback claim is unverified.
DELETE where soft delete would do. Once a row is gone, "reversible" now means "restore from backup," which is a much slower, much less certain path than a boring flip.
In place UPDATE that discards the old value with no snapshot. If you didn't capture the prior state somewhere (side table, corrections row, WAL), the update is only reversible by full restore, a heavier tool than the situation usually deserves.
Trusting pg verifybackup (or equivalent) as proof the restore works. It verifies the backup artifact's integrity, not that recovery to a target time actually succeeds in the stated duration. Both checks matter; they check different things.
Batch operations with no transaction boundary at all, so a failure partway through leaves the data in a state that is neither the old state nor the new one, the worst outcome, because now there isn't even a clean "before" to roll back to.
Treating the restore drill as a one time proof. A backup path that worked in Q1 and hasn't been exercised since is back to being a hypothesis by Q3. Reversibility is a maintained capability, not a certificate you earn once.

Common misconception.
"We take nightly backups, so anything can be undone."

A backup you have not restored is an assumption about the past, not a capability you currently hold. The question that actually matters isn't "do backups exist", it's "what is the exact command sequence, how long does it take, and when did it last succeed against this system, verified by someone checking the restored data, not just the exit code." If you can't answer that with a date, you don't have reversibility, you have an untested belief that happens to be stored on a disk somewhere.
"It's SELECT based logic, so it's read only and doesn't need a rollback plan."

The rollback principle applies to the operation, not just to writes. A migration that reads production, transforms, and writes elsewhere still needs the destination side reversible, and if the read informs a downstream decision (an escalation, a notification, a payout), that decision may need its own undo even though no row was mutated.

Check yourself.
You're about to run a batch UPDATE against 40,000 rows in a claims table. What's the first thing you write, not the UPDATE statement itself?

The reverse operation, or the snapshot step that makes a reverse operation possible (e.g., a capturing current values before the UPDATE runs). If you can't write the reverse, the forward operation isn't ready to run.
Your team says "we're fine, we have nightly backups." What two follow up questions turn that from a belief into a verified fact?

"When did we last actually restore one, into what, and did we check the data?" and "How long does a restore to point in time actually take?" Without dated answers to both, "we have backups" is unfalsified, not verified.
Why is a hard DELETE worse for reversibility than a soft delete with deleted at, even if both are followed eventually by the same physical removal?

The soft delete keeps the row (and its exact prior state) live and trivially reversible, flip deleted at back to NULL, right up until the later, separately scheduled hard delete job runs. A hard DELETE collapses "undo" immediately to "full restore from backup," a slower and less certain path, from the very first moment.
What does pg verifybackup actually verify, and what does it NOT tell you?

It verifies the integrity of a base backup, that the backup artifact itself isn't corrupt, without performing a full restore. It does NOT tell you that a point in time recovery using that backup plus WAL replay will actually succeed, nor how long that recovery takes. Those require an actual restore drill.
In the ledger/corrections row pattern, how do you "undo" a correction that turns out to be wrong?

You append another correction row reversing it, you never edit or delete the original entry. The balance is a running sum over all entries, so the full history of what was believed and when remains intact, and the "undo" is itself just one more auditable row.
What's the actual test this whole lesson reduces to?

"If this is wrong in an hour, what exactly do I run?" If you can't answer that in one specific, runnable sentence before the operation executes, the operation isn't ready, regardless of how confident you are in the forward logic.

Terms used.

See./dictionary.md for: PITR (point in time recovery), WAL (write ahead log), soft delete, blast radius, transaction boundary, snapshot (side table sense), corrections row.

Going deeper.
L02, Never Destroy the Source: the sibling principle, splitting COPY from DELETE to preserve an inspection window, and what "verified" actually means before you remove anything.
L04, Manage Blast Radius: the escalation ladder (COUNT becomes SELECT LIMIT becomes 1% in a transaction becomes throttled batch) that determines how much a single mistake, reversible or not, is allowed to touch././resilience failure handling/ index.md: rollback, retry, and recovery as a systems reliability discipline, this lesson's operator level habits sit on top of that foundation././processes/data migration safety/ index.md: the full runbook mechanics for a safe migration, of which "write the rollback first" is one component././database migrations schema evolution/ index.md: reversible schema change specifically (down migrations, additive then drop DDL patterns).


Part 8. Manage Blast Radius.

The Third Principle: Manage Blast Radius.
and are one lost clause apart. Blast radius is what's left standing after that clause goes missing, and containment has to be built into the system, not into your attention span.

Tier: Intermediate
Lesson handle: data custody/lessons/L04 manage blast radius.md

TL;DR.
Blast radius is "how much can this one mistake touch", measured before you find out the hard way.
Containment is structural. Careful people make this mistake anyway, so the fix is a workflow that survives the moment attention lapses, not a promise to pay closer attention.
The escalation ladder is a reflex, not a judgment call: count becomes sample and read becomes transact a 1% slice and inspect becomes batch the rest with a throttle and a stop condition, recording the count at every step.
Dry run modes and a tested kill switch are cheap insurance you build before you need them, not after.
The credential is also blast radius: scope it to read only, to a schema or tenant, to a checked out window, to one environment, and in regulated finance, to someone other than the person who wrote the migration.
These controls are the first thing proposed for removal near a deadline. That's precisely when they matter most.

Intuition.

You've probably run a query that had a WHERE clause you were certain was there, right up until it wasn't, a copy paste that dropped the last line, an IDE autocomplete that silently ate a token, a rebase that resolved a conflict by keeping the wrong half. The failure isn't a skill gap. It's that a single missing character in one line of text is the entire difference between "delete this tenant's stale records" and "delete every claim in the table," and nothing about typing the query correctly the first nine times protects you on the tenth.

So the question a custody minded engineer asks isn't "how do I avoid mistakes", you won't, not indefinitely, not across a career of operations against production data. The question is: given that this mistake will eventually happen to someone, including me, how much does it cost when it does? Blast radius management is the discipline of shrinking that answer in advance, before the specific mistake even has a shape.

This is the same shift as L02's copy then verify and L03's reversibility by design: don't trust the operation to go right, build the system so that when it goes wrong, the damage is small, visible, and stoppable.

What's actually happening.

Two forces make blast radius a distinct principle from "don't destroy the source" and "be reversible," worth its own discipline:

1. Scope errors are categorically different from logic errors. A logic error produces wrong values in the rows you meant to touch. A scope error touches rows you never meant to touch at all, and reversibility only helps if you notice before something downstream (a webhook, a cascading delete, a nightly export to a partner) has already acted on the bad state. The four step ladder below exists specifically to catch scope errors before they execute at full volume, which is a different failure mode than "I can undo this after the fact."

2. The credential you're handed is itself a blast radius decision, made once, that governs every operation you'll ever run with it. A superuser connection string handed to a junior engineer for a one off report is a standing decision that every future query, including the mistyped one, gets to run at full privilege, against every schema, every tenant, every environment that credential can reach. Scoping the credential is blast radius management applied before any specific query is even written.

Both halves of this lesson, the operational ladder and the credential design, are answers to the same question: when (not if) something goes wrong, what's the largest thing it can go wrong with?

The principle, stated precisely.

Before an operation can affect data, its maximum possible effect must be smaller than the actual damage anyone is willing to absorb, and that ceiling must be enforced by the system, not by the operator's confidence.

What this rules out:
Writing a destructive query and running it directly against production because "I've checked it twice."
Trusting a WHERE clause without independently confirming, via a separate read only query, how many rows it actually matches.
Any operation that goes from "not started" to "fully applied" in one step, with no observation point in between.
A dry run that only exists in your head ("I mentally traced through the logic") rather than as an artifact someone else could review.
A production credential that can do more than the task in front of you requires, "just in case," because requesting the narrower grant felt like friction.
Treating "the person who wrote the migration also approved it" as adequate in a regulated context, because a second pair of eyes is itself a blast radius control on human error, not a courtesy.

The workflow (copy this).

Treat this as a reflex for any operation that mutates or deletes at scale, not just the scary ones. The scary ones are exactly the ones that don't look scary until the clause goes missing.

Step 1, Count with the exact predicate.

Before writing a single mutating statement, run the identical predicate as a. Not an approximation of it, copy the WHERE clause verbatim.

If the number returned isn't roughly what you expected, too big, too small, suspiciously round, stop. That mismatch is the cheapest signal you will ever get that the predicate doesn't mean what you think it means.

Step 2, Select and actually read the rows.

Not "the count looked right." Pull a real sample and read it.

Read every column of every row. Confirm the tenant is the one you meant, the dates are the range you meant, the status values are the ones you meant. This step catches the class of bug where the count is right but the rows are wrong, e.g., matched because a join fanned out and the count coincidentally landed near your estimate.

Step 3, Run against a 1% slice inside an explicit transaction, and inspect before commit.

The transaction boundary is the point of this step: you get to look at the post condition with the operation still undone, and only commit once it matches what Step 1 and Step 2 led you to expect.

Step 4, Batch the remainder, throttled, with a stop condition, recording the count each pass.

Never run the full remaining volume in one statement, even after Step 3 passes clean. Batch it, log the row count affected on every batch, and give the loop an explicit stop condition, not just "until the table's empty," but a ceiling ("never process more than N batches without a human checking in") and a circuit breaker on anomaly (a batch that deletes 50x the size of every prior batch halts the run instead of continuing).

Each rung raises the stakes by roughly two orders of magnitude (one predicate check becomes ten rows becomes 1% becomes the rest), and each rung is cheap enough that skipping it to save time is never a rational trade against what it would cost to skip it and be wrong.

Dry run mode and the kill switch.

Any script or migration tool that runs this ladder in production should support a flag that executes every read (Steps 1 and 2, and the selection logic of Steps 3, 4) but logs the intended write instead of applying it. This is the artifact you attach to a ticket or a PR before anyone approves running it for real.

And the kill switch, a documented, tested way to halt a running batch job mid flight (a flag file the loop checks between batches, a feature flag, a SIGTERM handler that finishes the current transaction and stops), has to actually have been exercised at least once before you rely on it under pressure. An untested kill switch is the same self deception as an unrestored backup (see L03): a hypothesis, not a control.

How you prove you held it.

A principle nobody can check is decoration. Here's what "I managed blast radius" looks like as an artifact someone else can verify, not a claim you assert:
The ticket contains the Step 1 count, the Step 2 sample output, and the Step 3 transaction's pre/post counts, pasted in, not "I checked, it's fine."
The batch job's log shows a row count per batch and a final total that reconciles against the Step 1 count (accounting for any rows that changed state mid run, explicitly noted).
The dry run output exists as a file or log entry attached to the change, generated before the real run, so a reviewer can compare "what it said it would do" against "what the batch log says it did."
A second person can answer, from the credential grant alone, "what is the worst thing this credential could have done, even by accident?", and the answer is small. That's checkable by inspecting the grant (//IAM policy document), not by trusting a description of intent.
In a regulated finance context, the approver's identity in the ticket is not the author's, a query against your change management system for "migrations where author = approver" should return zero rows.

Produce the artifact.

Write the blast radius record for one real (or realistic) destructive operation you have run or are about to run. It should contain, in order:
The exact predicate and the Step 1 count.
Ten sampled rows from Step 2 (redact sensitive values, keep the shape).
The Step 3 transaction block and the pre/post counts you inspected before commit.
The batch plan for Step 4: batch size, throttle interval, max batches, and the anomaly condition that halts the run.
One sentence stating what the kill switch is and when it was last tested.
The credential used to run this: its scope (schema/tenant/environment), whether it's read only or time boxed, and who approved it if you're in a regulated context.

That document is the checkable proof. If you can't produce items 1, 6 for an operation you already ran, the operation wasn't contained, it worked, which is not the same thing.

Pitfalls.
Trusting the count without re deriving the predicate. Copy pasting the WHERE clause from the mutating statement into the is what makes Step 1 meaningful. Retyping it "from memory" reintroduces exactly the transcription risk the step exists to catch.
Sampling the first ten rows by insertion order instead of a representative slice. If the table is append only, without an may return only recent rows and miss an entire cohort the predicate also matches.
Treating the transaction in Step 3 as optional once Steps 1, 2 look clean. The transaction catches interactions Steps 1, 2 can't, triggers, cascading foreign keys, application level side effects fired by the write itself.
A throttle with no anomaly detection. A steady drip of still empties the wrong table completely if nothing compares each batch's size against the expected pattern.
A kill switch that exists in the code but was never invoked outside a demo. The first real test of a kill switch should not be the incident it was built for.
Standing superuser credentials issued "temporarily" that are never revoked. The temporary grant that outlives its task is the single most common way blast radius creeps back up after someone did the scoping work correctly once.
Removing the ladder "just this once" near a deadline. Covered on its own below because it's the pitfall that undoes everything else in this lesson.

Common misconception.
"I've run this exact kind of migration a dozen times, I don't need to step through the ladder again."

Familiarity with the pattern of an operation is not familiarity with this instance of it. The predicate is different every time, a different tenant, a different date range, a different table shape after last month's schema change. The ladder isn't there because you're inexperienced; it's there because the specific mistake that gets through is, by definition, the one your experience didn't anticipate.
"Blast radius is about the query. If I write good SQL, I've handled it."

The credential is blast radius too, independent of query quality. A perfectly correct DELETE statement run through a connection that also has write access to every other tenant's schema is still a bigger blast radius than the same statement run through a connection scoped to tenant 42's data only, because the next query, or the next person who reuses that connection string, inherits whatever scope you didn't bother to narrow.

The credential as blast radius.

Everything above assumes the query itself is the risk. The other half of blast radius is what the credential running it is capable of, regardless of what any single query says.

Read only roles when only reading. If a task is a report, an export, or an investigation, the credential used for it should not have write privileges at all, not because you distrust yourself, but because a read only grant makes an entire category of mistake (an accidental UPDATE left uncommented in a scratch script) structurally impossible rather than merely unlikely.

Scoping to a schema or tenant. In a multi tenant system, a credential scoped to one tenant's schema (or filtered through row level security enforcing tenant id) cannot touch another tenant's data even if the WHERE clause is wrong. This is the credential level version of Step 1's predicate check, a second, independent barrier that doesn't rely on the query being correct. See multi tenancy for how that isolation is actually implemented.

Time bounded checked out access over standing grants. A credential that expires in four hours, checked out for a named task and automatically revoked afterward, bounds the time dimension of blast radius: even a compromised or misused credential is only dangerous for its checkout window, not indefinitely. This is a specific instance of the general authorization principle that access should be granted for a purpose and expire with it, not accumulate.

Separate credentials per environment. Staging and production should not share a connection string, a template, or a secrets manager path that a copy paste error could confuse. The blast radius of "I ran the migration against the wrong environment" should be capped by the fact that staging credentials cannot reach production, not by the hope that nobody fat fingers a config value. (Storing and rotating those credentials safely is its own discipline, see secrets management and L07 for the custody angle on the credential itself.)

Segregation of duties in a regulated finance context. The person who wrote the migration is not the person who approves it running against production. This isn't about trust in the author's competence, it's the same logic as the transaction boundary inspection in Step 3, applied to humans: an independent check catches what the author's own review, run against their own blind spots, structurally cannot. In wealth management or payments contexts this is often a compliance requirement, not just good practice, and the audit trail needs to show two distinct identities, not one person wearing two hats in the ticketing system.

The scope of the credential, not the care taken with any one query, is what determines how large "wrong" can get.

The escalation ladder, each rung raises the volume by roughly two orders of magnitude, and each rung is an observation point before the next.

Name the pressure.

These controls will be the first thing someone proposes cutting near a deadline. "We know the predicate is right, let's just run it" is the sentence that precedes almost every scope error incident anyone tells stories about afterward. The ladder costs minutes; skipping it costs the minutes plus whatever the mistake actually touched, plus the time to notice, contain, and explain it. State that trade off out loud when the pressure shows up, not as a refusal, but as the honest cost comparison, the same stance this guide asks you to hold in L10.

Check yourself.
Why does the ladder require running the exact predicate as a COUNT, rather than a rough estimate of expected row count?

Because the risk isn't "did I guess the volume right", it's "does the predicate I'm about to mutate with mean what I think it means." Retyping or approximating the predicate reintroduces the transcription risk the count exists to catch. Copying it verbatim is what makes the count a check on the actual statement, not on your mental model of it.
What does the transaction in Step 3 catch that Steps 1 and 2 cannot?

Interactions triggered by the write itself, cascading foreign keys, database triggers, application level side effects, that only appear once the operation actually executes. Steps 1 and 2 are read only checks on the predicate and the matched rows; Step 3 is the first point where you observe what the operation does, with the option to roll back before committing.
Why is a standing, always on superuser credential a blast radius problem even if every query run through it has been correct so far?

Because blast radius is about the ceiling on possible damage, not the track record of actual damage. A superuser credential's ceiling is "everything it can reach," regardless of how careful anyone has been with it, and that ceiling governs the next query, including the one nobody has written yet.
In a regulated finance context, why isn't a careful, competent author's self review an adequate substitute for a separate approver?

Segregation of duties exists because an author's review of their own work shares the author's own blind spots, the missing clause they didn't notice the first time is unlikely to be noticed on a second read by the same person. An independent approver is a second, differently biased check, functionally the same logic as the pre commit inspection in Step 3, applied to people instead of transactions. It is often also a compliance requirement, not solely a technical best practice.
Why should a dry run's output be attached to a ticket rather than just described verbally ("I dry ran it, looks fine")?

Because a principle nobody can check is decoration. An attached dry run log is an artifact a reviewer can independently compare against the real run's batch log after the fact, "did what it said it would do match what it actually did", which a verbal assurance doesn't support.
What's the difference between "reversible" (L03) and "contained" (this lesson), and why do you need both?

Reversibility means you can undo the operation after it happens. Containment means the operation's maximum possible scope is small in the first place, so there's less to undo and less time before someone notices something is wrong. You need both because containment reduces how bad a mistake can get, and reversibility handles the part containment doesn't prevent, they're complementary, not substitutes for each other.

Terms used.

See the dictionary for: blast radius, dry run, kill switch, row level security, segregation of duties, time boxed access, standing grant.

Going deeper.
L02, Never Destroy the Source, the copy verify remove sequence this ladder's Step 3 transaction borrows its inspection habit from.
L03, Every Operation Is Reversible, designing the undo; this lesson is about shrinking what needs undoing in the first place.
L05, Completing the List, where blast radius management sits among the rest of the principle set.
L07, Secret Custody, the credential itself as sensitive data, including rotation and storage.
authorization, the mechanics of scoped grants, time boxed access, and least privilege that this lesson's credential half assumes.
multi tenancy, how tenant scoped isolation is actually implemented at the schema/row level.
secrets management, where credentials live and how they're issued, distinct from the custody posture toward them.
environments, the environment separation half of blast radius, in more depth.
risk management, the general discipline of bounding downside before it's realized, of which this lesson is one applied instance.


Part 9. Completing The List.

Completing the List, The Full Principle Set.
Three principles were the seed. This is the rest of the list, each one stated as a commitment, and each commitment paired with the artifact that proves you kept it.

Tier: Intermediate
Lesson handle: write the team custody charter

TL;DR.

"Don't destroy the source," "make it reversible," and "manage blast radius" (L02, L03, L04) are necessary and not sufficient. Nine more commitments complete the set: least data, provenance, minimisation outside production, no silent mutation, attributable action, defined retention, lawful purpose, encryption including temporary copies, and third party custody still being your custody, plus a tenth, right to be forgotten, that has to survive every copy you made along the way. Every one of them gets a checkable artifact. A principle nobody can check is decoration, not discipline. Then two legal corrections that engineers routinely get wrong in exactly the same direction: pseudonymised data is still personal data under GDPR, and HIPAA de identification reduces risk, it does not eliminate it.

Intuition.

Ben's staff level source said "list goes on" and stopped there, on purpose, it's an invitation, not a shortcut. The three seed principles are about the mechanics of one operation: don't burn the bridge, be able to undo, keep the damage small if you're wrong. But custody isn't one operation. It's the whole standing posture of a person who has credentials to someone else's data, across every operation, every day, whether or not anyone is watching. That posture has to answer questions the seed principles don't touch: How little did you take? Can you say where each row came from? Did you mask it before it left production? Is every change traceable to a name and a script, or did someone type an UPDATE into a GUI at 4pm on a Friday? Who read this file last month? When does it get deleted, and does "deleted" actually mean deleted everywhere? Was it under TLS the whole trip, including the fifteen minutes it sat in a dump file? If a vendor touched it, whose fault is it if they mishandle it? And if someone asks to be forgotten, does "forgotten" survive the three places you copied their row into?

None of these are new ideas to Ben, he's touched PHI, he knows what SELECT feels like when it shouldn't. What's new is naming each one as a commitment with a check, the same discipline the seed three already have. That's the whole contribution of this lesson: finish the list, and make every entry answerable, not just aspirational.

What's actually happening.

Underneath all ten commitments is one repeated move: turn a good intention into an artifact a second person can inspect without asking you. "I was careful" is not verifiable. "The ticket lists these seven columns, and the query that ran matches them" is. This is the same move as L02's "verified" and L04's "count before you delete", this lesson is where it gets applied across the rest of custody instead of just the copy move blast radius trio.

It also matters that these are commitments, not rules imposed on you. A rule is something compliance hands you; a commitment is something you hold because you understand what's on the other end of the row. The distinction isn't cosmetic, it's why L01 framed access as a liability you accept rather than a reward you're given. Everything below is what accepting that liability actually looks like in the weeds.

Every commitment below routes through the same test: artifact, checker, independently verifiable.

The principle, stated precisely.

Ten commitments, each stated as the sentence you'd actually say out loud, then what it rules out.

1. Least data. You take only the columns and rows the task requires, named explicitly before you run anything. Rules out: against any table holding PHI, account numbers, or SSNs; "I'll just grab the whole table, it's easier to filter later"; unscoped exports "just in case we need the rest."

2. Provenance. Every migrated row can answer where it came from, and every migration run can answer who ran it and when. Rules out: rows with no lineage back to source; a script that ran successfully with nobody able to say, six months later, who ran it or which version of the script.

3. Minimisation and masking outside production. Personal data does not leave the production boundary unmasked, and volume is cut to what the lower environment needs. Rules out: "we'll mask it eventually," a staging refresh that copies the whole production database because subsetting takes longer, unmasked PHI in a load test dataset because "it's not customer facing."

4. No silent mutation. Every change to data of consequence exists as a reviewed migration file or an audited script with a recorded row count, never a hand typed statement in a GUI. Rules out: "I just fixed it directly in the DB," an UPDATE with no diff anyone reviewed, a fix that exists only in someone's memory of having run it.

5. Attributable action. Every read and write against sensitive data traces to an individual, not a shared account, and the trace is queryable. Rules out: a shared app readonly login used by four engineers, "the service account did it" as an answer to "who accessed this," any credential nobody can attribute to a person.

6. Defined retention and deletion. Every data class has a written retention period, and deletion is a job whose output proves what it deleted, including backups, exports, logs, and analytics copies. Rules out: "we keep everything forever because storage is cheap," a deletion request satisfied in the primary table while three downstream copies still hold the row.

7. Lawful basis and purpose limitation. Data collected for one purpose is not repurposed without a fresh justification. Rules out: treatment data quietly feeding a marketing analytics pipeline because the columns happened to be sitting right there.

8. Encryption in transit and at rest, including temporary copies. Nothing sensitive moves or rests unencrypted, and every temporary artifact has an owner and a deletion date the moment it's created. Rules out: TLS on the API but a plaintext dump file sitting on with no owner and no expiry.

9. Third party custody is still your custody. Handing data to a vendor, contractor, or SaaS tool does not transfer your accountability for it. Rules out: "the vendor lost it, not us" as a complete answer; onboarding a data processor with no contractual or technical check on how they hold what you gave them.

10. Right to be forgotten survives every copy. A deletion or erasure request is not honoured until it reaches every denormalised copy, cache, and search index the row was ever written into. Rules out: deleting from the system of record while a search index, a read replica, or an analytics warehouse still serves the row.

The workflow (copy this).

Run this as a pass over any system before you'd call its custody "held," not just once at onboarding:
List the data classes it touches (PHI, PANs, PII, financials) and confirm each has a written retention period, commitment 6.
Pull the last migration or bulk load script and confirm it carries explicit columns, not, commitment 1, and that migrated rows carry source system / source id / load run id, commitment 2.
Check the lower environments (staging, QA, analytics) for that data class with a targeted scan, commitment 3.
Grep recent change history for direct GUI edits vs. reviewed migration files, commitment 4.
Run the "who read this" query against the audit log for a specific record, commitment 5.
Find one temporary artifact (a dump, an export, a CSV) currently sitting somewhere and check it has an owner and a deletion date, commitment 8.
Pick one vendor with access to this data class and confirm there's a documented control on their handling of it, commitment 9.
Trace one deletion all the way to every denormalised copy, commitment 10.

If any step has no answer, that's not a hypothetical gap, it's the item to fix before the next migration touches that data class.

How you prove you held it.

Each commitment above maps to a specific, runnable check.

Least data, the ticket or PR names the columns; compare against the query:

Provenance, every migrated row and every run is traceable:

Minimisation and masking outside production, a clean scan of non prod for sensitive patterns:

No silent mutation, the change exists in version control with a recorded count:

Attributable action, the query every custody review should be able to answer on demand:

If this query can't be written because there's no per user access log, that's the finding.

Defined retention and deletion, the deletion job's own output is the proof:

A retention job that only reports "success: true" hasn't proven anything, see the same trap called out in L02's treatment of "the job said success."

Lawful basis and purpose limitation, the checkable form is a review question, not a query: "What was this data collected for, and does the current use match that purpose? If not, is there a fresh, documented basis for the new use?"

Encryption including temporary copies, the checkable artifact is a registry entry, not a feeling:

A temp file with no line in a registry like this is, by definition, nobody's responsibility, which means it's everybody's risk.

Third party custody, a documented control, not a shrug: does the contract or integration specify data handling terms, and can you point to the clause?

Right to be forgotten surviving copies, a traced deletion, checked against every known copy:

Produce the artifact.

Write your team's custody charter, one page, ten sections, one per commitment above. For each section: the commitment in one sentence, the artifact that proves it, and the named role (not person) who checks it before credentials are handed out for that data class. This is the document a new hire reads before they get their first production login, and the document a reviewer points to when a migration PR skips a step. Keep it to one page, a charter nobody reads because it's twelve pages is worse than no charter.

Pitfalls.
Treating masking as a substitute for subsetting. Masking a full production sized copy for staging still leaves you moving an unnecessarily large volume of data through more systems than needed. Subset first, then mask what's left.
Confusing "reversible" (L03) with "pseudonymised." A tokenised or pseudonymised field is deliberately reversible by design, that's a property of the field, not of your migration process. Don't let the vocabulary overlap convince you pseudonymisation satisfies your reversibility commitment from L03; it's a separate axis entirely.
Writing the retention schedule and never testing the deletion job against it. A retention policy with no deletion job that actually runs is a document, not a control.
Assuming provenance columns are enough without a run log. source system/source id tell you where a row came from. They don't tell you who moved it or when, that's the run log's job, and skipping it leaves half the lineage question unanswerable.
Trusting a vendor's SOC 2 badge as the entire commitment 9 check. A certification is evidence, not a substitute for knowing what data you actually sent them and under what terms.

Common misconception.
"We anonymised the data, so GDPR doesn't apply anymore."

Almost always what happened is pseudonymisation, not anonymisation, and the two are not interchangeable. Under GDPR Art. 4(5), pseudonymised data has had identifiers replaced with a token or key that can be reversed with additional information held somewhere. That reversibility means pseudonymised data remains personal data, fully in scope for GDPR, no matter how well disguised it looks. Genuine anonymisation, irreversible, with no key anywhere that could re link it, is the only thing that exits GDPR scope entirely. EU supervisory authorities have taken enforcement action specifically against organisations that labelled data "anonymised" when re identification was still technically feasible. If there's a vault, a mapping table, or a key anywhere, call it pseudonymised and keep treating it as personal data. This is engineering guidance, not legal advice, get counsel to confirm the classification on anything that matters.
"We ran de identification, so the data is safe now."

De identification reduces risk; it does not eliminate it. HIPAA recognises two pathways. Safe Harbor removes a defined list of 18 identifier categories from the dataset (say "18 categories", don't enumerate them from memory; verify the current list against HHS guidance before quoting it), combined with no actual knowledge that what remains could re identify someone. It's mechanical and lower effort. Expert Determination has a qualified expert apply statistical methods and certify, in a documented and dated report, that re identification risk is "very small", this path can retain more granular data (partial dates, regional geography) but demands real expertise and governance. HHS OCR itself acknowledges neither pathway eliminates re identification risk, both just bring it down to a "low and acceptable" level. Treat de identified data with continuing care, not as data that has graduated out of custody obligations. This is engineering guidance, not legal advice.

Check yourself.

A migration script pulls into a staging table "to be safe, in case we need extra columns later." Which commitment does this violate, and what's the fix?

Least data (commitment 1). The fix is naming the exact columns the task needs in the ticket before the query is written, and writing the query to match. "In case we need it later" is not a data minimisation justification, if a future task needs more columns, that's a new, explicitly justified pull.

A teammate says "I just ran a quick UPDATE directly against production to fix the bad rows, it was faster than writing a migration." What's missing, and why does it matter even though the fix worked?

Commitment 4, no silent mutation. What's missing is a reviewed migration file or an audited script with a recorded row count, the change exists only in the teammate's memory and the database's current state, with nobody else able to verify what changed, confirm the row count matched expectations, or reproduce it if it needs to run again elsewhere. "It worked" isn't the standard; "a second person can verify what happened" is.

Someone tells you "the data's pseudonymised, so we're fine to send it to the analytics team without a fresh privacy review." Is that correct?

No. Pseudonymised data is still personal data under GDPR Art. 4(5) because it remains reversible with the right key. Sending it to a new team for a new purpose (analytics vs. the original treatment purpose) also raises commitment 7, purpose limitation, a fresh justification is needed regardless of pseudonymisation status.

A deletion request comes in and the engineer deletes the row from the primary patients table, confirms zero rows, and closes the ticket. What's likely still missing?

Commitment 10, the row may still exist in a search index, a read replica, an analytics warehouse, or a backup. "Deleted" isn't honoured until every denormalised copy is checked, which is why the checkable artifact is a query across every known copy, not just the system of record.

A vendor handling your PHI for an integration has a data breach. Your team's first instinct is "that's on them, we had a contract." Is that the correct posture?

No, commitment 9, third party custody is still your custody. A contract may allocate liability, but it doesn't transfer your accountability to the people whose data it was, and it doesn't answer whether you had a technical or contractual control in place before handing the data over. The check is: did you know what you sent, to whom, and under what terms, before the breach, not after.

Why does a retention job that logs "deletion job completed successfully: true" fail to satisfy commitment 6, even if it actually did delete the right rows?

Because the artifact doesn't let a second person verify it. The commitment requires the job's output to show what it deleted, table by table, row by row, including backups, exports, logs, and analytics copies, the same "the job said success only means it didn't throw" trap named in L02. A boolean flag is not evidence; a row level deletion log is.

Terms used.

Pseudonymisation, anonymisation, Safe Harbor, Expert Determination, provenance, purpose limitation, retention schedule, blast radius, data class, see./dictionary.md for definitions.

Going deeper.
L02, Never Destroy the Source, the verification discipline this lesson's artifacts borrow from.
L04, Manage Blast Radius, the containment half of custody; this lesson is the completeness half.
L06, Chain of Custody in Motion, what happens to provenance and encryption commitments once data is actively moving between systems.
L07, Secret Custody, the credential itself as a tenth kind of sensitive data.
L08, Non Production Data, the full masking/tokenisation/subsetting technique set behind commitment 3././data privacy pii lifecycle/ index.md, what PII is and its lifecycle (not re taught here)././privacy compliance law/ index.md, the legal regimes behind GDPR and HIPAA in full././secrets management/ index.md, how secrets are actually stored, referenced from commitment 8's temporary copy discipline.


Part 10. Chain Of Custody In Motion.

Chain of Custody in Motion.
Data at rest is protected by whatever controls someone already built around it. Data in motion is protected by whatever you remember to do in the next twenty minutes, and it lands wherever was convenient.

Tier: Intermediate
Lesson handle: Produce a movement record for a real transfer, including a timestamped destruction confirmation for every temporary copy it created.

TL;DR.

A migration doesn't produce one copy of the data, it produces a trail of them: a dump on someone's laptop, an unowned staging table, an S3 object left on default permissions, a CSV pasted into a Slack thread to "just check something quick," a file in nobody remembers creating. Each is a full fidelity copy of the source with none of the source's controls. The discipline here is two things done together: route every artifact through one named, access controlled, encrypted staging area instead of wherever was closest to hand, and verify the move itself with the same rigor a financial auditor would demand, row counts, checksums, referential integrity, business rule checks, continuously during the move and again as a full reconciliation afterward. This lesson owns the auditable record of a transfer. The runbook for actually executing a safe migration lives in processes/data migration safety, read this lesson for what you must be able to prove, that one for how to do the mechanics.

Intuition.

Think about what happens physically when you move a couch. You don't need a chain of custody for the couch sitting in the living room, it's been there for years, everyone knows whose it is, the room has a lock on the door. The exposure is entirely in the move: the ten minutes it's sitting in the driveway, the moment it's half on and half off the truck, the stop at the storage unit that was supposed to be temporary and became six weeks.

Data behaves the same way. The production database has years of accumulated access controls, network boundaries, audit logging, and encryption at rest wrapped around it. The instant you pg dump it, none of that travels with the file. The dump is just bytes on a disk, whichever disk happened to have the psql client installed. If that disk is your laptop, the couch is now sitting in your driveway with the encryption, the network firewall, and the audit trail left behind in the living room. The data didn't get less sensitive when it moved. It got less protected.

The reflex this lesson is building: every time production data changes location, including "just for a second," including "only I saw it," including "it's just for testing", ask two questions. Where exactly did the copy land, and who is responsible for making it stop existing? If you can't answer both immediately, you already have an unaccounted for copy, and unaccounted for copies are how breaches happen, not because someone attacked you, but because a spreadsheet three exports removed from the original outlived everyone's memory of it.

What's actually happening.

A typical SQL Server becomes Postgres migration, done by a competent engineer under time pressure, generates artifacts nobody planned:
A or dump file lands wherever the export tool defaulted to, often a personal machine, because that's where the DBA tool is installed.
A staging table gets created in the target database "temporarily" to hold the raw import before transformation, and outlives the migration because nobody owns dropping it.
An intermediate CSV or Parquet file gets pushed to S3 for a batch job to pick up, into a bucket whose default ACL was never audited for this use case.
Someone hits a discrepancy, exports ten rows to a CSV, and pastes it into Slack to ask a teammate "does this look right to you?", and now PHI or account data is sitting in a chat history with its own retention and search index, subject to none of the database's controls.
A sits on a laptop because someone needed to eyeball it once and forgot to delete it.

None of these are malicious. Each one, individually, felt like the fastest way to answer a real question in the middle of a real migration. The cumulative effect is that the "one" copy of sensitive data now has five or six shadow copies, none of which show up if you ask "who has access to the customer table", because none of them are the customer table. They're derivatives, sitting outside every control that question was designed to check.

The fix isn't discipline in the moment, nobody successfully "remembers to be careful" under deadline pressure at 4pm on a Friday. The fix is removing the decision: there is exactly one place data in motion is allowed to sit, it is provisioned in advance, and using anywhere else is simply not the easy path anymore.

The principle, stated precisely.

Every temporary copy created while moving data has a named staging location, a named owner, and a destruction deadline set at the moment it is created, and no exceptions are made for "just this once" copies that live outside that location.

What this rules out:
Dumping to whatever machine has the tooling installed, rather than to the designated staging host.
Creating a staging table or bucket without deciding, before you create it, who drops it and by when.
Pasting sample rows into chat to ask a question, sanitize or reference by row ID instead.
"Temporary" artifacts that have no calendar entry, ticket, or job responsible for their deletion, if nothing is scheduled to delete it, it will not get deleted.
Treating verification as "the job didn't error", a silent truncation, a bad join, or a dropped batch all complete successfully while being wrong.

The workflow (copy this).

Every artifact passes through one staging area with an owner and a deadline; nothing is destroyed until reconciliation passes.

In practice, that means before you run anything:
Name the staging area up front. One bucket, one schema, one host, encrypted at rest, access scoped to the people doing this specific migration, and nowhere else. Not "wherever pg dump defaults to."
Register every artifact the moment it's created. A line in the migration ticket or a row in a tracking table: file/table name, owner, creation timestamp, destruction deadline. If you can't name an owner, you haven't earned the right to create the artifact yet.
Run continuous checks during the move, not just at the end, live row counts as batches complete, schema drift detection if the source schema can change mid migration, incremental checksums per batch, and all or nothing commit per batch so a failure doesn't leave a half loaded partition indistinguishable from a complete one.
Run the full reconciliation pass after completion, see below for the technique set.
Destroy every staging artifact on schedule and log the destruction with a timestamp. This log entry is the artifact this lesson exists to produce.

How you prove you held it.

The checkable artifact is a movement record: one document (a ticket, a structured log, a row in a migrations audit table) per transfer that lists every copy the transfer created, and closes each one out. A principle nobody can check is decoration, this is the check.

A minimal movement record has, per artifact:

A migration with no such record and no such log is not verified, it's a claim. "The job said success" tells you the process didn't throw an exception. It says nothing about whether the numbers agree, and it says nothing about whether the dump file someone made along the way still exists on a laptop somewhere.

The integrity technique set, in depth.

This is the substance of "verified," not the process of running a job.

Row count comparison. Compare counts on both sides, per table and, at real scale, per partition. Any variance must be traced to an explicit, named transformation rule, a documented dedup step, a documented filter ("we exclude soft deleted rows"), never left as "close enough."

Checksums / hash totals. SHA 256 is the commonly used default. Hash over data blocks or over a concatenation of key fields per row, then compare aggregate hash sets between source and target, this catches transposed values and silent truncation that a row count alone would miss.

Run the equivalent query shape against the source with the same column order and compare the resulting aggregate hash.

Aggregate sums on numeric fields. For money columns especially, sum of account balance on the source must equal the sum on the target, to the cent. This is the single check most likely to catch a dropped row or a duplicated one in a financial domain migration.

Per column null rate checks. A silently failed type coercion, a date field that fails to parse, a foreign key lookup that misses, shows up as a column that was 2% null on the source and is suddenly 40% null on the target. Row counts alone don't catch this; the row is still there, just wrong.

Referential integrity re check post load. Every foreign key that held on the source should still resolve on the target. An orphaned row after a migration is usually a batching bug, not a data quality issue from the source.

Business rule and calculated field validation. Spot check derived values, an account age days computed column, a total claims paid rollup, against independently recomputed values on the target. This catches bugs in the transformation logic itself, which none of the above checks are designed to find.

Two phase validation.

During the move: live row counts as each batch commits, schema drift detection (did the source add a column mid migration?), incremental checksums per batch rather than waiting for the whole table, and all or nothing commit per batch so a partial failure is visibly a failure, not a silently half loaded table.

After completion: the full reconciliation pass, every check above run end to end across the whole dataset, not just the last batch, with the results written into the movement record.

Manual reconciliation does not scale and does not stay honest at any real volume, a human skimming a diff of ten thousand rows will miss the one that matters. Automate the check set into a script or CI job that produces the reconciliation artifact as its output, not as a side effect someone has to remember to capture.

Produce the artifact.

Take a real transfer you've run, or the next one you run, and produce the movement record described above:
List every artifact the transfer created, dump files, staging tables, exported files, anything that held a full or partial copy of the data outside the source and final target.
For each, record: location, owner, creation timestamp, destruction deadline set at creation (not decided afterward).
Attach the reconciliation results, row counts, checksum comparison, null rate check, referential integrity check, with a timestamp.
Destroy each artifact on schedule and log the destruction timestamp against it.
The finished record should let a second person, who was not involved in the migration, answer "does anything from this transfer still exist anywhere it shouldn't?" without asking you.

Pitfalls.
Trusting "the job completed" as verification. Completion means it didn't throw. It says nothing about whether the numbers agree.
A staging table with no drop date. If nothing is scheduled to remove it, it becomes permanent by default, and permanent by accident is exactly the unaccounted for copy this lesson is about.
Default bucket/object ACLs. An S3 bucket created quickly for "just this migration" frequently inherits broader permissions than anyone intended to grant, and nobody circles back to check.
Screenshots and pasted rows in chat as a debugging shortcut. It feels lightweight; it is a permanent, searchable, unencrypted by your controls copy of real data sitting in a system with its own retention policy you don't control.
Checking counts but not checksums. A table can have the exact right row count and still have transposed or corrupted values in some rows, count agreement alone is a weak signal.
Treating "in transit" as covered by TLS alone. TLS protects the wire; it says nothing about where the file sits once it lands.

Common misconception.
"We deleted the temp files when we finished, so it's fine." Deletion after the fact, remembered informally, is not the same as a destruction deadline set at creation and confirmed with a timestamp. The first depends on someone's memory holding under deadline pressure; the second is a check anyone can audit later. If there's no log entry showing the deletion happened and when, you cannot actually distinguish "we deleted it" from "we meant to."
"Masking the data in staging solves the exposure." Masking addresses whether the staging copy itself is sensitive, it does nothing about the raw dump or CSV that existed for the ten minutes before masking ran, and does nothing about whether that raw copy actually got destroyed. See L08 for masking specifically; this lesson is about accounting for every copy regardless of whether it was masked.

Check yourself.

1. A migration script completes without errors. Is the migration verified?
AnswerNo. Completion without an exception only means the process didn't throw, it says nothing about whether row counts, checksums, null rates, and referential integrity actually agree between source and target. Verification requires an independent reconciliation pass whose results are recorded.

2. You export ten rows to a CSV to ask a teammate whether a value looks right. What should you have done instead?
AnswerReference the rows by primary key/ID and let your teammate query them directly in an environment with the same access controls as the source, or route the export through the named staging area with an owner and destruction deadline, not a chat message, which has its own retention and search index outside your control.

3. Row counts match exactly between source and target. Is that sufficient verification?
AnswerNo. Matching counts can coexist with transposed values, silently truncated fields, or corrupted rows. Checksums over key fields, aggregate sums on numeric columns, and null rate checks catch classes of error that row counts alone cannot.

4. A staging table created during a migration is still in the database three months later. Who is at fault?
AnswerWhoever created it without registering an owner and a destruction deadline at creation time. "I meant to drop it" is not a control, a scheduled deadline recorded up front is.

5. During a migration, a batch fails partway through. What should already be true so this isn't a crisis?
AnswerThe batch should have been wrapped in an explicit transaction with all or nothing commit, so the failure leaves the target in its pre batch state rather than a half loaded, ambiguous one, and the source should still be untouched, per never destroying the source.

6. Why is a null rate check useful when a row count check already passed?
AnswerA row can survive the migration and still be wrong, a failed type coercion or a missed foreign key lookup can turn a populated column into NULL without changing how many rows exist. Null rate comparison catches this class of silent corruption that row counts cannot see.

Terms used.

See./dictionary.md for: staging area, reconciliation, checksum, referential integrity, PITR, blast radius, movement record.

Going deeper.
processes/data migration safety, the runbook mechanics of executing a safe migration; this lesson owns the auditable record, that one owns the how to.
database migrations schema evolution, schema change specifics when the move also changes structure, not just location.
L02: Never Destroy the Source, the copy verify then remove sequence this lesson's staging discipline depends on.
L04: Manage Blast Radius, scoping the credentials used during the move itself.
L08: Non Production Data, masking and subsetting when a staging copy is destined for a lower environment rather than straight destruction.
test data management, if any artifact from this transfer is repurposed as test data rather than destroyed.


Part 11. Secret Custody.

Secret Custody, The Keys Are Data Too.
A production credential is not a convenience you keep handy. It is sensitive data in its own right, and it gets the same custody discipline as the rows it unlocks, because in practical terms, it is every one of those rows.

Tier: Advanced
Lesson handle: Run a secret custody drill that ends in an actually performed, timed rotation, not a tabletop exercise, a real revoke and reissue against a real system.

TL;DR.
The credential is data. If you wouldn't leave a CSV of patient records on your laptop, don't leave a production connection string there either, same object, different encoding.
A production secret never comes to rest on a laptop: not in, not in a saved DBeaver/Postico connection profile, not in shell history, not in a synced password manager note. It is checked out for a task, scoped to that task, and it expires.
Rotation is a calendar routine, not an incident response. An org that has only ever rotated a secret while on fire has never actually proven the rotation path works, and will discover the broken downstream dependency at the worst possible moment.
The critical correction: deleting a secret from git history does not invalidate it. / BFG plus a force push scrubs the string from the repo. It does nothing to the credential, which is still valid at the issuing system and is already in the hands of anyone who cloned or scraped it before the scrub.
Correct order, always: rotate first (revoke, reissue, confirm the old value is dead), history cleanup second. History cleanup with a live secret still behind it is theater.
Storage mechanics, vaults, KMS, secret injection at deploy time, belong to secrets management. This lesson is the posture you hold around those mechanics: how a secret behaves as it moves through your hands.

Intuition.

Ben has handled PHI at a telehealth company. Picture the instinct that's probably already automatic there: you don't screenshot a patient chart into Slack, you don't leave an export sitting in Downloads, you don't email a spreadsheet of DOBs to yourself "just to work on it tonight." That instinct exists because the data is recognized as sensitive the moment you look at it.

Now picture the credential that opens the connection to that same database. It's a string of characters, it doesn't look like a patient. It looks like config. And that's exactly the failure: engineers who would never leave a PHI export on a laptop will paste a production connection string into a file, into a saved DBeaver profile, into a Slack DM to a teammate who's stuck, without the same flinch, because the credential doesn't look like the data it protects.

But functionally, the credential is the data, amplified. A CSV export is a static, bounded copy of some rows. A live production credential is a standing, renewable, unbounded claim on all the rows, for as long as it stays valid, and it comes with write access the export never had. If custody of the rows matters, custody of the key that opens all the rows at once matters at least as much, arguably more, because one leaked credential is a bigger blast radius than one leaked export.

In a regulated finance context this gets sharper still: a leaked production DB credential for a wealth management platform isn't "some rows leaked," it's "every account balance, every dependent, every transaction, for every client, indefinitely, until someone notices and rotates." The secret is the master copy of the exposure.

What's actually happening.

Three separate failure modes hide under "we handle secrets fine," and they need to be told apart because each has a different fix.

1. Secrets at rest on developer machines. A file with a production DATABASE URL. A saved connection profile in a GUI client with the password box checked "remember." A credential typed into a terminal and now sitting in or forever, readable by anything with disk access. A password manager entry synced across every device you own, "notes" field containing the prod Mongo URI because it was faster than looking it up. None of these are attacks. They're just where credentials go to retire, quietly, on hardware that isn't scoped, isn't audited, and isn't yours to keep forever.

2. Secrets committed to source control. Not usually deliberate, a config file gets committed before the catches it, a debugging session leaves a hardcoded connection string that gets pushed "temporarily," a CI script embeds a token inline instead of pulling it from a vault. The moment it's pushed, it exists in every clone, every fork, every mirror, and every automated scraper that harvests public GitHub pushes in near real time. This is the failure mode this lesson spends the most time on, because the wrong intuition about how to fix it is widespread and actively dangerous.

3. Secrets that never rotate. Not a moment of exposure, a slow accumulation of risk. The API key issued three years ago for a one off migration script, still valid, still able to authenticate, and nobody remembers it exists let alone whether it should still work. Rotation as a practice atrophies precisely because nothing bad happens until it does, the day someone leaves the team, the day a key does leak, the day an audit asks "when did you last rotate this" and the honest answer is "we've never had to."

All three modes share the same underlying gap: the secret is being treated as configuration, a value you set once and stop thinking about, instead of as custody, something you hold actively, on a clock, with an expectation that you'll eventually have to prove you handled it correctly.

The principle, stated precisely.

A credential is held on loan, for a task, for a bounded time, and its validity is something you actively maintain, not something you assume persists until proven otherwise.

What this rules out, directly:
Standing personal credentials for production systems that never expire and never get checked out per task.
Any production secret persisted on a developer laptop in a form that survives past the task it was needed for, files, saved GUI connection profiles, shell history, notes apps, screenshots.
Treating "we've never rotated this" as evidence rotation isn't needed, rather than as evidence the rotation path is untested.
Treating history scrubbing (BFG, force push) as a remediation for a leaked secret. It is repo hygiene. It is not incident response.
Rotating only reactively, in response to a suspected leak, with no rehearsed, working procedure for doing it calmly.

The workflow (copy this).

When you need a production credential for a task:
Check it out, from the vault, the secrets manager, the break glass process, scoped to the narrowest role that does the job (read only if you're reading, scoped to one schema/tenant if that's all the task touches; see L04 for the blast radius reasoning behind this).
Use it for the task. Do not persist it anywhere outside the tool that's actively using it, no copy paste into a notes file "in case I need it again," no saved connection profile with the password box checked.
When the task ends, the credential either expires on its own (short TTL, ideally) or you explicitly release/revoke it. Don't rely on memory to "remember to remove it later."
If a GUI client is involved (DBeaver, Postico, TablePlus, MongoDB Compass), use its connection without persisted password mode, or a throwaway profile you delete when the task is done, not a permanently saved profile with prod credentials sitting in its config file on disk.

On a calendar, independent of any incident:
Rotation is scheduled, quarterly, monthly, whatever cadence the secret's risk profile justifies, the same way a backup restore drill is scheduled (L03).
The rotation run: reissue the credential at the source system, deploy the new value to everything that needs it, confirm every consumer picked it up successfully, then revoke the old value.
Record the run: what rotated, when, who ran it, what broke (if anything) when the old value went dead. A rotation that silently breaks a downstream job you didn't know depended on the old key is exactly the failure the drill exists to surface on a Tuesday, not during an actual incident.

If a secret is discovered in git history or leaked some other way:

Step 1 is the only step that changes the actual risk. Steps 2 and 3 are important, but they are cleanup and investigation, not containment.

Rotation (purple) is the only step that neutralizes the leak, everything after it is cleanup and investigation.

How you prove you held it.

A principle nobody can check is decoration. Here's what "we practice secret custody" looks like as an artifact rather than a claim:
A CI job that fails the build on a detected secret, not a Slack message someone might read. Gitleaks or TruffleHog wired into pre commit hooks and CI, and a record of what it caught.
A rotation log, a short, dated record: secret rotated, system, operator, timestamp, and confirmation that the old value was tested and rejected. Not a ticket that says "rotated the key" with no evidence attached, the entry should include how you confirmed the old value was dead (a failed auth attempt against it, logged).
A query or dashboard showing time since last rotation per credential class, so "we rotate regularly" is a number you can pull up, not a belief.
GitHub's native secret scanning alerts (and for registered token types, its partner auto revocation) as a second, independent layer, worth having even with Gitleaks/TruffleHog in CI, because it catches what slips past pre commit hooks on a stray push.
A grep of developer machines' actual state during a periodic audit, not accusatory, just factual: does anyone have a with a prod value in it, a saved GUI profile with a password field populated, a password manager note with a raw connection string. This is the check that catches failure mode number 1, which none of the git focused tooling above ever sees.

Produce the artifact.

Run a secret custody drill on a real (non critical, or intentionally low stakes) credential you actually have authority to rotate, a personal API key, a dev/staging DB user, a service account token for a side project. Do the real thing, not a simulation:
Identify the credential and everywhere it's currently used.
Reissue it at the source system.
Deploy the new value everywhere it's needed.
Revoke the old value.
Actually attempt to authenticate with the old value and confirm it fails.
Time the whole thing, start to finish.
Write down what broke, if anything, and why, a config file you forgot, a cached connection pool that needed a restart, a downstream job that failed until it picked up the new secret.

The write up is the artifact. If step 5 or step 7 surfaces nothing, no old value still works surprise, no forgotten consumer, that's a real result worth recording, not a wasted drill. If it does surface something, you've just found, on a low stakes credential and on your own schedule, exactly the kind of gap that would otherwise surface on a production credential during an actual incident.

Pitfalls.
Treating a d as safe because it's not tracked. It's still a plaintext production credential sitting on a laptop, readable by any process or person with disk access, backed up by whatever backs up that laptop, and gone the moment the laptop is lost or the disk imaged.
Saved GUI connection profiles. DBeaver, TablePlus, and similar tools happily persist a password to disk (often in a config file, sometimes weakly obfuscated rather than encrypted) when the "save password" box is checked, which is the default click. That file is now a standing secret store nobody's auditing.
Shell history. Typing a connection string with an embedded password directly on a command line puts it in / in plaintext, often synced or backed up, for as long as that history file exists.
Password manager notes as a dumping ground. A password manager is built and audited for credential storage in its intended fields, but a free text "notes" field holding a raw production connection string, synced across every device tied to the account, bypasses whatever access controls the manager's structured vault entries might have.
Rotating credentials but not touching the consumers. Reissuing a secret at the source and not confirming every downstream service picked up the new value means the old value is dead, but so is the pipeline that still has the old value cached.
Believing history scrubbing worked because the string is gone from. The scrub changed the repo. It changed nothing about the credential's validity at the system that actually checks it.
Skipping the rotation drill because "nothing's on fire." That's precisely the condition under which the drill is cheap. Waiting until something is on fire is choosing to learn the rotation path's gaps under the worst possible time pressure.

Common misconception.
"We force pushed a scrubbed history after BFG ran, so the leaked key is handled."

No. BFG (or ) rewrites your repository's history. The credential itself, the actual password, API key, or token, is unaffected; it's still sitting valid at whatever system authenticates it (the database, the API provider, the cloud account), and it's already in the possession of anyone who cloned the repo, forked it, or ran an automated scraper against it before the scrub happened. Public GitHub pushes are actively scraped for exactly this pattern, often within minutes, GitGuardian's 2026 report cites roughly 29 million hardcoded secrets pushed to public GitHub in 2025 alone (a 34% year over year increase), and found that 64% of secrets that were valid back in 2022 are still unrevoked today. That second number is the real story: the industry's gap isn't detection, scanners catch plenty, it's rotation. Finding a leaked secret and not rotating it is functionally the same as not finding it at all.
"It's fine, the repo is private."

A private repo bounds the known audience, it doesn't bound it to zero, and it says nothing about whether the credential was already scraped by a CI log, a build artifact, a fork made before it went private, or a departed collaborator's still valid local clone. Rotate on discovery regardless of repo visibility; visibility changes your exposure estimate, not your remediation step.

Check yourself.
A teammate finds a production API key committed three months ago, buried a dozen commits back. What's the first action, and why does order matter here?

Rotate the key at the issuing system first, revoke the old value, issue a new one, confirm the old value now fails, deploy the new value to consumers. History cleanup (BFG/filter repo, force push) comes after. Order matters because the exposure risk lives at the issuing system, not in the git history, scrubbing history first while the old key is still valid protects nothing; anyone who already has the old key still has a working credential.
Why isn't a 'd file containing a production DB password an acceptable place to keep it?

only keeps it out of the repository. The file still exists in plaintext on the developer's disk, gets swept up in whatever backs up that machine, is readable by anything with local disk or process access, and survives indefinitely with no expiration and no audit trail, none of which is true of a properly checked out, scoped, expiring credential from a secrets manager.
An org has never had a documented secret rotation incident. Is that evidence rotation is unnecessary, or evidence of something else?

Evidence of something else, most likely that the rotation path has never been exercised at all, which means nobody actually knows whether it works: whether every consumer would correctly pick up a new value, how long a full rotation takes, or what breaks silently along the way. Untested rotation is a hypothesis, exactly like an unrestored backup (see L03), the absence of an incident proves nothing about whether the mechanism functions.
Why does the checkable artifact for rotation need to include confirming the old value fails, not just that the new value works?

Because the risk being managed is the old, potentially exposed value staying valid. If the new value works but nobody actually tested the old value against the issuing system, the "rotation" may have just added a second working credential alongside the first, leaving the actual exposure (the compromised or leaked one) completely live. Confirming the old value now rejects authentication is the only check that proves the exposure was actually closed.
What's the difference between what Gitleaks/TruffleHog catch and what a manual laptop audit catches, and why do you need both?

Gitleaks and TruffleHog scan git repositories and history, they catch secrets that made it into commits, tracked or historical. They see nothing about a file that was 'd, a saved GUI connection profile, shell history, or a password manager note, none of which ever touch git. A periodic manual (or scripted) check of developer machines' actual filesystem/config state is the only thing that catches the "never committed, just sitting on the laptop" failure mode, which is arguably the more common one in practice.
A rotation drill on a low stakes credential surfaces that one downstream job silently kept using the old cached value for an hour after rotation. Was the drill a failure?

No, this is the drill succeeding at its actual purpose. It found a real gap (a consumer that caches credentials and doesn't reload promptly) on a low stakes secret, on a schedule you controlled, instead of on a production credential during a live incident where that same gap would have meant the "revoked" secret kept authenticating for an hour past when everyone assumed it was dead.

Terms used.

See./dictionary.md for definitions of: credential rotation, secret scanning, blast radius, checked out access, standing access, break glass access, TTL (time to live), verified secret.

Going deeper.
secrets management, the storage mechanics this lesson deliberately doesn't re teach: vaults, KMS, injection at deploy time, encryption of secrets at rest.
L04 manage blast radius.md, scoped, time bounded credentials as a blast radius control; the reasoning behind "checked out for a task" here.
L03 every operation is reversible.md, the restore drill discipline this lesson's rotation drill is modeled on; an untested backup and an untested rotation path are the same category of false confidence.
L09 when it goes wrong.md, what happens after a leaked secret turns out to have been used; containment, disclosure clocks, and why quiet remediation is not an option.
incident response, the handling process once a credential exposure is treated as an incident rather than a routine finding.
cicd pipelines, where secret scanning gates (Gitleaks/TruffleHog in CI) actually get wired in as an enforced step rather than a suggestion.
supply chain security, the broader risk surface of third party tokens and service credentials beyond the ones you personally hold.


Part 12. Non Production Data.

Non Production Data, The Hardest Habit to Fix.
A production copy in staging is the most normalised bad practice in the industry, the same records, behind a fraction of the promised controls, and nobody thinks of it as a decision anymore.

Tier: Advanced
Lesson handle: Prove, with a query, whether a lower environment holds real personal data.

TL;DR.

Staging, QA, and dev environments are where custody discipline goes to die, because nobody experiences them as production. They carry weaker auth, broader developer access, looser network exposure, less monitoring, and longer lived snapshots, while frequently holding the exact same rows as the system they're supposed to be a safe rehearsal space for. GDPR treats this as a minimisation and privacy by design failure, not a grey area. The fix is not "be more careful with the staging refresh", it's a technique set with correct selection criteria: masking, tokenisation, synthetic data, and subsetting, applied deliberately and documented, never assumed. Two corrections matter in 2026: masking alone is no longer treated as sufficient without subsetting and a stated justification, and "shadow data", real identifiers leaking into logs, analytics, backups, and non prod copies outside the environments anyone actually scoped, is an active, ongoing gap that a once a year review does not close.

Intuition.

Nobody sits down and decides "let's put real patient records in an environment with weaker access controls, no audit trail anyone reads, and a laptop friendly export button." It happens by accretion. Someone needed to reproduce a bug that only showed up "with real data." Someone needed realistic volume to test a report. Someone ran a database restore from a production backup because it was the fastest way to get staging looking right, and nobody circled back to ask what that restore actually contained. Each step was locally reasonable. The aggregate is a full copy of your production custody obligations, sitting in an environment nobody built to honor them.

The tell is in how differently people treat the two environments while holding the same data in both. Production gets scoped credentials, an audit log someone occasionally reads, network restrictions, encryption at rest that was actually verified. Staging gets a shared login three people know from memory, a database port open to the office network "for convenience," a snapshot from eight months ago nobody's rotated, and a CSV export feature nobody thought to lock down because "it's just staging." The environment changed. The sensitivity of what's inside it didn't.

This lesson is about closing that gap, not by making staging as locked down as production (that usually isn't the actual goal, and it defeats the purpose of a lower environment being cheap to work in), but by making sure staging simply doesn't hold the thing that needs that level of protection in the first place.

What's actually happening.

Three properties compound to make non prod data the highest probability place a real breach originates from, even though it's rarely where anyone is looking.

Weaker everything, same payload. Lower environments are deliberately built to be easy to reset, easy to access, and cheap to run, that's the whole point of having them. Weaker auth (often a single shared credential), broader developer access (the entire team, sometimes contractors, sometimes an external QA vendor), looser network exposure (no VPN requirement, permissive security groups), less monitoring (nobody's alerting on a SELECT against staging), and longer lived snapshots (a restore from six months ago that nobody scheduled to expire). None of that is a mistake in isolation, it's what makes a dev environment usable. It becomes a liability only when the data inside carries production grade sensitivity and nobody adjusted for it.

Nobody is watching. Production access typically has some review process attached, even if imperfect, an access request, an expiring grant, a manager who signs off. Staging access accretes silently. A contractor who left eighteen months ago may still have a login. An analyst added "just to look at one thing" never gets removed. The audit log, if one exists, sits unread, because nobody assigned ownership of reading it. This is the specific failure Spain's data protection authority (the AEPD) has published guidance on: breaches that trace back not to the production system with all its controls, but to the pre production copy that quietly held the same data with none of them.

The legal framing is explicit, not implicit. GDPR Article 5 states data minimisation as a first principle, you process only what's necessary for the purpose. Article 25 requires data protection by design and by default, meaning the default configuration of a system (including its non prod copies) should already minimise exposure, not rely on someone remembering to lock it down after the fact. Put together, these two articles are usually read as: test environments must not contain unmasked personal data from real users. If you have a real operational reason to use real data in a lower environment, the expectation is that you mask or pseudonymise it, subset it down to what you actually need, and write down why, not that you get a pass because it's "only staging."

The principle, stated precisely.

A lower environment earns the right to hold data shaped like production only if it holds data that isn't actually anyone's, masked, tokenised, synthetic, or a justified, documented, minimised subset of the real thing.

What this rules out:
Restoring a raw production backup into staging "to save time," with no masking step in between.
Treating "we masked the obvious columns" (name, email) as done, while account numbers, free text notes, or derived fields still carry real information.
Letting a masking step lapse after the first setup, a refresh script that copies production and forgets to re run the mask.
Copying the full production volume into a lower environment when a representative subset would answer the same testing question.
Assuming a "non prod" label on an environment changes what obligations apply to the data inside it. The obligation follows the data, not the environment name.

The workflow (copy this).
State the actual need. What is this lower environment for, reproducing a bug, load testing a query, training a model, letting QA click through a flow? The need determines how much fidelity you actually require, which determines how aggressively you can strip real information without breaking the exercise.
Default to synthetic or masked, not real. Ask "can this be done with fake data?" before asking "how do we protect the real data?" Most functional and UI testing needs realistic shape, not real content.
If real shaped data is required, subset first. Reduce volume before you touch sensitivity, a thousand representative rows test a join as well as ten million do, and every row you don't copy is a row you never have to protect, mask, or account for later.
Mask or pseudonymise what remains, deliberately, per column. Not "mask the columns that look sensitive", enumerate every column that identifies a person or could combine with others to do so, and apply a documented technique to each one.
Document the justification. If any real (even masked) data is used, write down why synthetic data wasn't sufficient, what was masked and how, and who approved the exception. This is the artifact a regulator or an internal audit will ask for.
Set an expiry on the copy. A staging refresh is not a one time event, schedule when this copy gets rotated, and don't let a working masking pipeline quietly become "the pipeline we ran once in 2024."
Scan the result before calling it done. Run a sensitivity scan against the lower environment as a release gate, not a one time audit, see below.

The path real data has to earn before it's allowed into a lower environment, and the recurring check that keeps it honest.

Choosing the right technique.

Four techniques exist, and picking the wrong one for the job is its own failure mode.

Masking / obfuscation, irreversible substitution of realistic looking fake values for real ones (a fake name that still looks like a name, an account number that still passes a format check). This is the right default for non production data, precisely because it's irreversible, you're not supposed to be able to get the real value back from a staging database, and if you could, it wasn't really masked.

Tokenisation, replacing an identifier with a token that maps back to the real value via a vault, under access control. This is reversible by design, which makes it wrong for most non prod use (if staging can de tokenise, staging holds the real data in every way that matters) but correct for the specific case of payment card numbers, where PCI DSS treats tokenisation as the standard scope reduction mechanism: a system that only ever touches the token, with no path to the vault and no ability to affect the cardholder data environment, can be considered out of PCI scope entirely.

Synthetic data generation, building a statistically representative dataset that was never derived from any real person's row. This is the right choice when even masked real data carries too much risk to move at all, the emerging default for feeding data into AI/ML training pipelines, where you often need volume and statistical shape but have no legitimate reason to touch a real identity.

Subsetting, reducing the volume of data copied, independent of masking. This is the step teams skip, because it doesn't feel like a security control, it feels like a storage optimisation. Treat it as a control anyway: every row you don't copy into a lower environment is a row that can never leak from that environment, be forgotten in a stale snapshot, or show up in someone's screen share eighteen months from now.

Real commercial tooling exists in this space as evidence the category is mature, not as an endorsement of any vendor's specific claims: Tonic.ai and Synthesized focus on masking and synthetic generation for dev/test/ML pipelines; DATPROF and Broadcom's Test Data Manager combine masking, synthetic data, subsetting, and provisioning workflows. Don't take a vendor's marketing copy as a substitute for verifying what a chosen tool actually does to your specific columns.

How you prove you held it.

A principle nobody can check is decoration. Here's what "we don't have real personal data unmasked in a lower environment" looks like as something you can actually verify, rather than something you hope is true.

Query the environment directly for shapes that look like real PII. Don't ask the team "did we mask it", ask the database.

Run a sensitivity scan as a scheduled job, not a one off audit. Point a pattern scanner (custom regex sweep, or a vendor tool if you have one) at every table in the lower environment and fail the build, or page someone, if it finds a hit. This is the direct answer to shadow data: the problem isn't that nobody ever checked, it's that nobody checks continuously, so a re introduced leak between the annual review dates goes unnoticed for months.

Diff the masking config against the schema. When a new column gets added to a production table, the masking pipeline needs to be told about it explicitly, otherwise a refresh silently copies the new column unmasked. A checkable artifact: a script that compares the live schema's column list against the masking config's column list and fails if there's a column in one and not the other.

Keep the documented justification as a real file, not a Slack message. For any lower environment holding real (even masked) data, there should be a short document: what's masked, what technique, who approved using real data instead of synthetic, and when this copy is due for refresh or deletion. If you can't produce this document on request, you don't actually have a masking policy, you have a masking habit that happened once.

Produce the artifact.

Take one lower environment you have access to right now, staging, QA, a local dev database seeded from a production dump, and run this:
List every table that could plausibly hold personal data (names, emails, account identifiers, health or financial fields).
For each, run a targeted query similar to the ones above, tuned to what that table actually stores, checking for values that look like real (not masked/synthetic) data.
Record the result: table, column, suspect row count, and, if the count is non zero, whether that's a known, justified exception (documented) or an actual gap.
If it's a gap, don't quietly fix it and move on. Report it the way any other custody finding gets reported (see the next lesson on exceeding your custody), because "I found unmasked PII in staging and fixed it myself" without telling anyone is exactly the kind of quiet remediation that principle argues against.

The deliverable is the query results and the finding, not a clean bill of health assumed in advance.

Pitfalls.
Masking the obvious columns and stopping. Name and email are the columns everyone remembers. Free text fields (support notes, clinical notes, memo lines), foreign key joined data that re identifies someone through combination, and derived/calculated fields (an age computed from a masked but still real birthdate) are the ones that get missed.
A masking pipeline that isn't re run on every refresh. It gets built once, works, and then someone changes the refresh script to "just restore the latest backup" for speed, quietly dropping the mask step. Treat the masking step as part of the refresh, not an optional extra stage.
Confusing "masked" with "anonymised" for compliance purposes. They are not the same claim, and the difference is legally load bearing, see the note below.
Treating a single annual scope review as sufficient. Shadow data, PII or PANs that drift into logs, analytics warehouses, backup archives, or non prod copies outside your intentionally scoped systems, accumulates continuously. PCI DSS 4.0.1 requires ongoing scope validation (with requirements phasing in through 2025, 2026), not a once a year checkbox; the same logic applies to GDPR minimisation even where no formal annual review requirement exists.
Skipping subsetting because masking feels like "enough." Current guidance treats masking without volume reduction as necessary but not sufficient, a smaller masked dataset is a smaller blast radius even if the mask itself is later found to be imperfect.
Letting synthetic data quietly get replaced by "just a small sample of the real thing" under deadline pressure, because the synthetic generator didn't produce realistic enough edge cases. If synthetic data isn't good enough, that's a signal to invest in a better generator or fall back to masked and subsetted real data through the proper process, not to grab a raw sample "just this once."

Common misconception.
"We masked it, so it's anonymised, GDPR doesn't apply to this copy anymore."

This conflates two legally distinct states. Pseudonymisation (GDPR Art. 4(5)), which is what most masking and all tokenisation actually is, replaces identifiers with something that can, in principle, be reversed or re linked given additional information (a mapping table, a vault, a masking seed). Pseudonymised data remains personal data, fully in scope for GDPR. Only true anonymisation, irreversible, with no key or method that could plausibly re link it to a person, takes data outside GDPR's scope entirely. Several EU supervisory authorities have taken enforcement action against organisations that labelled data "anonymised" when re identification was still technically feasible. If your masking process could theoretically be reversed by someone with the right access or the right auxiliary dataset, call it pseudonymised and keep treating it as personal data, don't let the word "masked" do the legal work of "anonymised."
"It's just staging, nobody's going to look."

The AEPD's published guidance on dev/pre production breaches exists precisely because this assumption is common and wrong. Lower environments are frequently more exposed than production, not less, broader access, weaker monitoring, longer lived copies, while holding data that carries the same obligations. The environment's informality is the risk, not a mitigant.

Check yourself.
Your team masks name and email before copying production data to staging, but leaves the clinical notes field untouched because "it's unstructured, hard to mask." What's the gap, and what would you do about it?

Unstructured free text fields routinely contain names, dates, and identifying details even when structured columns are masked, a clinical note that says "patient reports symptoms began after her daughter's wedding on the 14th" re identifies someone even with the name column scrubbed. The options are: exclude the field from non prod copies entirely, replace it with synthetic placeholder text, or run it through a redaction/NLP based scrubber and treat the result as unverified until spot checked. "Hard to mask" is a reason to invest more, not a reason to skip it.
A colleague says "we tokenised the card numbers in the analytics warehouse, so that system is out of PCI scope." What's missing from that claim?

Tokenisation only removes a system from PCI scope if that system has no ability to de tokenise (no access to the vault) and no ability to impact the cardholder data environment. If the analytics warehouse's service account can call the detokenisation API, or if the warehouse can influence the CDE in some way, it's still in scope regardless of the token substitution. Scope reduction is a property of access and capability, not just of what column format the data sits in.
Your masking pipeline was built two years ago and has run unattended since. What's the specific failure mode you should check for first?

Schema drift: new columns added to the production table since the pipeline was built are not in the masking config, so a refresh copies them straight through unmasked. Check by diffing the live schema's column list against the masking config's covered column list, any column present in one and not the other is a live gap.
Someone argues synthetic data is always safer than masked real data, so you should never use masked real data in non prod. When would masked and subsetted real data still be the right call?

When the testing need genuinely requires statistical properties, edge cases, or realistic messiness that a synthetic generator doesn't yet reproduce faithfully, a data quality bug that only reveals itself against real world irregularities, for instance. In that case, masked and subsetted real data used with a documented justification is the correct, defensible choice, the goal is minimising exposure while still solving the actual engineering problem, not dogmatically avoiding real data regardless of cost.
How would you check, right now, whether shadow data exists in your systems, PII or PANs sitting somewhere nobody scoped?

Scan beyond the systems everyone already thinks of as "holding the data": application logs (does a request log ever print a full request body containing PII?), analytics/BI tables built from joins against sensitive tables, backup archives of non prod environments, and any CSV/export artifacts generated for one off reports. A recurring pattern matching scan across all of these, not just the primary production and staging databases, is what catches shadow data; a review scoped only to the "known" systems, by definition, misses it.
Your staging refresh restores from the latest production backup weekly, and masking runs as a separate step afterward. What's the failure window, and how would you close it?

Between the restore completing and the masking step finishing, staging briefly holds fully unmasked production data, and if the masking step fails silently (crashes, times out, errors on a new column) without blocking the environment from being marked "ready," staging can be left holding real data indefinitely while everyone believes it's masked. Close it by making masking a hard gate: the refresh pipeline should not mark the environment usable, and ideally should not open it to broader staging level access, until the masking step has completed and been verified (e.g., the same sensitivity scan query from this lesson, run as a post step check) with a clean result.

Terms used.

Masking, tokenisation, pseudonymisation, anonymisation, subsetting, synthetic data, PII, PAN, PCI scope, shadow data, see the dictionary for precise definitions.

Going deeper.
(././secrets management/ index.md), this lesson covers non prod data; the credentials that would grant access to it are covered there, and in this guide's own Secret Custody lesson.
(././test data management/ index.md), the operational discipline of building and maintaining test data pipelines; this lesson covers the custody obligation that discipline has to satisfy, not the tooling mechanics.
(././environments/ index.md), how lower environments are structured and isolated generally; this lesson is specifically about what data should and shouldn't be allowed to live in them.
(././privacy compliance law/ index.md), the fuller legal treatment of GDPR Art. 5/25 and related regimes; this lesson only pulls the two hooks directly relevant to non prod copies.
(././data privacy pii lifecycle/ index.md), what counts as PII and how it moves through its lifecycle broadly; this lesson assumes that grounding and focuses on one specific stage of exposure.
Previous lesson: Secret Custody Next lesson: When It Goes Wrong

This is engineering guidance, not legal advice. Consult qualified counsel for how these regimes apply to your specific systems and jurisdiction.


Part 13. When It Goes Wrong.

When It Goes Wrong, Exceeding Your Custody.
The defining moment isn't the careful migration; it's the twenty minutes after you realise you ran the update against the wrong environment.

Tier: Expert
Lesson handle: Write your disclosure trigger list before you need it, and rehearse the first sentence.

TL;DR.
You have exceeded your custody the instant you touch data you weren't authorised to touch, in a way or a volume you didn't intend. This includes the quiet versions: a query that returns more rows than the predicate implied, an export that lands in the wrong bucket, a credential pasted into the wrong terminal window.
The first move is containment, not fixing. Stop the process, preserve state, and do not start quietly undoing things, uncoordinated remediation destroys the evidence (including access logs) that would tell anyone, including you, what actually happened.
Containment is not cover up. The line between "I stopped, preserved evidence, and told someone" and "I quietly restored it and said nothing" is the line between a mistake and misconduct, because your organisation may have legal notification obligations that depend entirely on facts only you currently hold.
Multiple regulatory clocks can start the moment you become aware of an incident, and they run in parallel, not in sequence. The practical rule is to work to the shortest applicable deadline, which is impossible if the one person who knows is still deciding whether to say anything.
This is engineering guidance, not legal advice. It exists so you recognise the moment and act inside the first twenty minutes; your organisation's incident response process and counsel own everything from declaration onward.

Intuition.

Every other lesson in this guide describes how to hold data well: copy before you delete, write the rollback before you run the operation, scope the blast radius, keep the chain of custody intact in motion. This lesson is about the moment all of that discipline still wasn't enough, because a wrong environment variable, a stale connection profile, a script that resolved to prod instead of staging, or a moment of simple fatigue put you somewhere you didn't mean to be.

The instinct in that moment is almost universal and almost always wrong: fix it quietly, fast, before anyone notices. It feels responsible, you caused the problem, you're taking ownership, you're sparing everyone the disruption. It is actually the single most dangerous thing you can do, for a reason that has nothing to do with courage or honesty in the abstract: fixing destroys the evidence needed to know how bad it was. If you restore the row before anyone has captured the audit log showing who else read it, you've made it permanently impossible to answer "who saw this and when", a question you do not get to answer unilaterally, because the answer may determine whether your company owes disclosure to a regulator, a client, or the people whose data it is.

The senior engineer version of "I take ownership" is not "I quietly fixed it." It's "I stopped everything, wrote down exactly what I did and when, and told the person whose job it is to decide what happens next, within minutes, not after I'd tried to make it go away."

What's actually happening.

Three separate things are colliding in the twenty minutes after a custody exceeding event, and conflating them is what causes people to freeze or hide:
The technical incident, data was read, written, deleted, or exported outside its intended scope. This is the part engineers are trained to think about: what's broken, how do I fix it.
The evidentiary window, for a short period, the system holds a true, un tampered record of exactly what happened: which rows, which queries, which credential, which timestamp, which downstream reads. Every remediation action you take before that record is captured (a rollback, a re run, a delete and reload) risks overwriting or obscuring it.
The disclosure clock, separate from both of the above, certain facts (a suspected breach of personal data, PHI, or financial records) may trigger legal notification obligations that start ticking from the moment someone in the organisation "becomes aware," not from the moment it's confirmed, not from the moment it's fixed, and not from the moment leadership is comfortable talking about it.

The failure mode is treating this as one problem, "the bug", and solving only layer 1, alone, quietly, because that's the part that feels like your job. It isn't only your job anymore the moment it involves data you were trusted with. Layers 2 and 3 belong to the organisation, and the organisation cannot act on them if you haven't told anyone.

The principle, stated precisely.

The commitment: the moment I recognise I have exceeded my custody, my first action is to stop and preserve, my second action is to tell someone with the authority to decide what happens next, and I do not attempt unsupervised remediation in between.

What this rules out:
Quietly running a corrective UPDATE or restore before anyone else knows an incident occurred.
Deciding on your own that "it's fine, nobody will have seen it", you cannot know that without the access logs, and reasoning your way to that conclusion privately is exactly the failure mode this principle exists to prevent.
Treating "I already fixed it" as an acceptable substitute for "I told someone it happened." Fixing without disclosing removes the organisation's ability to meet obligations it may not even know it has.
Waiting until you're certain how bad it is before saying anything. Certainty is not the bar for telling someone; recognition is.
Clearing your own terminal history, closing the tab, or otherwise reducing the trace of what you did, even with good intentions ("tidying up"), this reads identically to concealment after the fact.

The workflow (copy this).

The moment you recognise you've exceeded custody, ran against the wrong environment, an export went somewhere it shouldn't, a query returned data outside your scope, a credential ended up in the wrong place:
Stop. Kill the running process, close the connection, do not issue another statement against the same target. Do not "just quickly" undo it.
Do not touch it further. No corrective queries, no manual restores, no deletes of what you created. Every additional action is another thing that has to be reconstructed later and another opportunity to make the picture worse.
Capture what you know, immediately, in writing, timestamped. What command or script ran, against what connection string/environment, at what time, what you believe it touched (table, rows, file, bucket), and what you have not yet verified. Do this in a place that survives you closing your laptop, a ticket, an incident channel, an email, not a scratch note only you can see.
Tell someone with the authority to act, immediately, not after you've assessed severity. That's your lead, your manager, whoever your organisation's incident response process names as the first contact. State it plainly: what happened, what you've stopped, what you have not touched.
Preserve the evidence that scopes the incident. Access logs, query logs, the exact rows or objects affected, any export destination, these establish who could have read what, and they are exactly what uncoordinated "fixing" tends to overwrite.
Hand off to the incident response process. From here, containment scope, notification decisions, and remediation sequencing are a coordinated decision, not a solo one. This lesson stops at the handoff, see././incident response/ index.md for what happens from declaration onward.

The twenty minute path: stop and disclose before you touch anything further. The dotted branch is the one that turns a mistake into misconduct.

How you prove you held it.

A principle nobody can check is decoration, here's what the check looks like for this one:
The timestamp gap. Compare the timestamp of the triggering event (the bad query, the misdirected export) against the timestamp of your first disclosure message. A short, honest gap is the artifact that demonstrates the principle was followed. A long gap, or a disclosure that only appears after someone else noticed, is the artifact that shows it wasn't.
The access log, untouched. Can someone pull the read/query log for the affected table or object covering the incident window, with no gaps and no signs it was queried then cleared by the person who caused the incident? That log is the actual evidence the "manage blast radius" and "attributable action" principles from earlier lessons were built to produce, this is the moment they get used.
A written incident note that predates the fix. If the remediation ticket exists but there's no note, message, or ticket describing the problem before the fix was applied, that's the check failing in the specific way this lesson warns about.
The affected scope statement, revisable. "I believe it touched X" written early and updated as more is learned, versus a single after the fact summary written once everything was already resolved, the former is checkable disclosure, the latter is retrospective narrative.

Produce the artifact.

Write the first disclosure message you would actually send, right now, before you need it, this is your disclosure trigger list and first sentence rehearsal:

Draft your own disclosure trigger list, the short list of conditions under which you commit, in advance, to sending a note like this without waiting to assess severity first. A reasonable starting list:
A write, delete, or export ran against an environment or scope you did not intend.
A query returned rows or a volume you did not expect, and you cannot immediately rule out that it was read or exported further.
A credential was entered, pasted, or transmitted somewhere other than its intended destination.
You are not sure whether something counts, uncertainty itself is on the list, because "I wasn't sure so I didn't say anything" is the exact failure mode this lesson targets.

Then rehearse the first sentence, literally say it out loud once. "I need to report that I just ran a migration script against production instead of staging." The rehearsal matters because the sentence is hardest to say the first time, under real pressure, and having said it once in the abstract makes it far more likely you say it immediately instead of after you've talked yourself into a delay.

Pitfalls.
Treating "I already fixed it" as equivalent to disclosure. It isn't. Fixing without telling anyone removes the organisation's ability to assess and meet obligations it may have, obligations that depend on facts only you hold in that moment.
Waiting for certainty before reporting. You will rarely be certain in the first twenty minutes. Recognition, not certainty, is the trigger.
Assuming "nobody will have seen it" without evidence. This is a private judgment call about something the access log, not your intuition, is built to answer. Preserve the log; don't reason around it.
Cleaning up your own trace "to reduce noise." Clearing history, closing tabs, deleting your own export before anyone reviews it, regardless of intent, this is indistinguishable from concealment once someone else is reconstructing the timeline.
Conflating the technical fix with the disclosure decision. They are handled by different people on different timelines. Fixing fast is good; fixing instead of disclosing is the failure.
Assuming one clock. If the incident touches EU personal data and US health data and a state resident's financial data simultaneously, three notification regimes may all be running at once, on different deadlines, from the same moment of awareness.
Treating this as a legal question you're unqualified to answer, and therefore not raising it at all. You're not being asked to determine notification obligations, that's for legal/compliance. You're being asked to surface the facts fast enough that the people who do determine that have time to.

Common misconception.
"If I fix it quietly and nobody notices, no harm was done."

Harm isn't measured by whether anyone notices, it's measured by what was actually read, copied, or exposed, which only the preserved log can establish. Fixing it quietly doesn't undo that; it just removes the evidence anyone would need to find out, and removes the organisation's chance to meet obligations that may already exist independent of whether the mistake is visible.
"Disclosure is a legal/compliance decision, so an engineer reporting up isn't really 'disclosure' yet, I can wait until I'm sure."

Internal disclosure, telling the person whose job it is to decide, is the trigger event for everything downstream, including any external notification clock. Waiting to be "sure" before you say anything internally is functionally the same as sitting on a clock that may already be running.
"The rollback script is ready, so acting immediately to restore is the responsible thing to do."

Having a rollback ready (Lesson 3) is exactly right, for a coordinated remediation after disclosure and evidence preservation. Running it solo, before anyone else knows, converts a documented, reversible operation into an unsupervised action that can overwrite the very log needed to scope the incident.

Check yourself.

You run a script against what you believe is staging and a downstream Slack alert fires that only exists in production. What is your very first action?

Stop, don't run another statement, don't try to "confirm" by querying further against the same target. Then capture what you know in writing and tell someone with authority to act. Confirming or fixing comes after disclosure, not before.

Why is "I already restored the correct data, so I don't need to report it" specifically dangerous, even if the restore was technically successful?

Because the restore may have overwritten the access log evidence needed to determine who read the data before it was corrected, and because the organisation may have a notification obligation that depends on facts about the exposure window, facts that no longer exist to be assessed once the restore has happened silently.

Name two distinct regulatory notification clocks that could start from the same incident, and what triggers each.

GDPR: notification to the supervisory authority without undue delay, and where feasible not later than 72 hours from the controller becoming aware of a qualifying breach. HIPAA: a 60 day window from discovery for notifying affected individuals, subject to law enforcement delay requests and any stricter state law. Both can start from the same event if it involves EU personal data and PHI simultaneously.

Why is "work to the shortest applicable deadline" the practical rule when multiple regimes could apply, and what does that rule assume must already have happened?

Because different regimes' clocks run independently and the organisation must not miss any of them; meeting the tightest one satisfies the others' timing even if scope differs. The rule assumes disclosure has already happened early enough that anyone is even tracking the clocks, it fails immediately if the person who knows the facts hasn't told anyone yet.

What's the difference between "containment" as taught in this lesson and "cover up," given that both can look like "I stopped and I'm not talking about it publicly"?

Containment means you stopped, preserved the evidence, and told the people internally who need to know and can act, silence is directional (not broadcasting externally before the organisation decides how) but full disclosure has happened where it needs to. Cover up means the people who need to know don't know, the mistake was hidden rather than contained, and the organisation loses the ability to assess or meet any obligations it may have.

Your organisation has no formal incident response process and you're not sure who "someone with authority" even is. Does that change your first action?

No, it changes who you tell, not whether or how fast. Escalate to whoever is the most senior person reachable (your manager, a team lead, whoever owns the affected system) immediately, and say so explicitly in your note if the reporting path is unclear. The absence of a clean process is itself something worth naming in the disclosure, not a reason to delay it.

Terms used.

See./dictionary.md for: custody, blast radius, chain of custody, notification obligation, breach, PHI, personal data, controller (GDPR), disclosure clock.

Going deeper././incident response/ index.md, everything from the moment an incident is declared onward: triage, coordinated remediation, external communication, postmortems. This lesson stops at the handoff; that guide owns the process.
L04 manage blast radius.md, the access logs and scoped credentials this lesson leans on for evidence exist because of the containment structures taught there.
L02 never destroy the source.md and L03 every operation is reversible.md, the rollback discipline that makes coordinated remediation possible after disclosure, as opposed to solo remediation before it././privacy compliance law/ index.md, the legal regimes themselves (GDPR, HIPAA, state breach notification statutes) in full; this lesson only teaches the engineer's behaviour in the moment, not the law.
L10 building a custody culture.md, why honest early reporting only happens where reporting a mistake is survivable, and how to build that culture before you need it.


Part 14. Building A Custody Culture.

Building a Custody Culture.
Nine lessons taught you how to hold data well. This one asks whether anyone still holds it well after you leave the room.

Tier: Master
Lesson handle: L10 building a custody culture

TL;DR.

A principle that lives only in one senior engineer's head is a single point of failure with a headcount of one. This lesson is about converting the nine principles you've now learned, never destroy the source, every operation is reversible, manage blast radius, the full list, chain of custody, secret custody, non production data, when it goes wrong, from things you remember to do into things a pipeline enforces, a checklist verifies, and a junior can learn by watching you refuse a shortcut under real pressure. Culture is what happens when the person who taught the rule isn't in the room and the rule still holds.

Intuition.

Think about the last team you worked on. If the one engineer who "just knows" not to run an unmasked prod dump against staging goes on vacation, gets promoted into management, or leaves for another job, does the practice survive? If the honest answer is "probably not, someone will eventually do the obvious looking wrong thing because nobody told them," then what you have is a habit, not a culture. A habit is one person's discipline. A culture is a set of commitments that outlives any single person holding them, because the commitments have been written down in a form other people, and machines, can check.

This is the same move software engineering made decades ago with code review and CI. Nobody would accept "we trust Dave to remember to run the tests" as a testing strategy. Data custody is at the exact same maturity inflection point most teams haven't crossed yet: the tacit expert judgment phase, where the person with the best instincts is a bottleneck and a liability, versus the checkable discipline phase, where the instinct has been turned into an artifact anyone can inspect.

What's actually happening.

Every principle in this guide started as somebody's scar tissue. "Never destroy the source" exists because someone, somewhere, ran a migration that deleted before it verified, and it went badly enough that the org now teaches the lesson. The failure mode this lesson addresses is what happens to that lesson over time inside an organization:
It's tribal. The rule exists as something a senior engineer says in a Slack thread or mentions in a 1:1. It gets transmitted person to person, imperfectly, to whoever happens to be mentored by that person.
It decays with scale. Every new hire who wasn't personally mentored is one hire further from the source. By the time the team is 30 people, most of them learned "be careful with prod" as a vibe, not a procedure.
It disappears under pressure. The people who remember the rule best are exactly the people who get pulled into the incident, the deadline, the outage, the moments when the rule matters most and is most likely to get skipped, because nobody is watching, and vigilance is the only thing enforcing it.
It has no artifact. When something goes wrong, there's no evidence anyone thought about custody at all, no rollback file, no row count log, no signed off pre flight review, so the org can't even learn from the incident cleanly, and when it goes wrong, the reconstruction is guesswork.

The fix is not "hire more careful people" or "tell people to be careful more often." It's converting each principle from a belief you hold into either (a) a mechanism that enforces it without a human remembering, or (b) an artifact that proves a human checked it, filed in the design docs, tickets, and review templates where it can be audited later. See design docs adrs for how to make that durable in your team's actual documentation practice.

The principle, stated precisely.

Every custody commitment must be either automated so it can't be skipped, or turned into an artifact so it can be checked, a principle that is neither is decoration, not discipline.

What this rules out:
"We trust our engineers to be careful" as the entire control for a class of risk that has already caused incidents elsewhere.
Onboarding docs that describe custody norms in prose with no linked checklist, review gate, or CI check that actually enforces any of it.
A senior engineer's personal habits (LIMIT before a broad query, counting rows before a delete) that live only in their fingers and have never been written down for anyone else to inherit.
Reviewing "was this migration safe?" as a vague sign off instead of walking a named checklist and recording the answer.
Treating the pre flight custody review as a formality to get through, rather than a real decision point where "not yet" is an acceptable, expected outcome.

The workflow (copy this).

For every custody principle your team holds, run it through this conversion pass:

Every principle either becomes a pipeline gate or a reviewed artifact, anything that stays purely tacit doesn't survive the person who holds it.

Concretely, for each of the nine prior principles, ask: automate, or artifact?

Notice the honest asymmetry in the last row: not everything automates. Some principles will only ever be artifacts, a written checklist, a recorded decision, a rehearsed sentence. That's fine. The failure is leaving a principle as neither.

How you prove you held it.

A principle nobody can check is decoration. For this lesson specifically, the artifact is the pre flight custody review, a real, filed checklist walked through before anyone is handed production credentials or runs a migration against real customer data. It should look something like this, and it should end in a recorded decision, not just a set of ticked boxes:

The last line matters most. A pre flight review where "not yet" is never a real answer isn't a review, it's a rubber stamp. If your team's reviews have a 100% approval rate, that's evidence the review isn't doing anything.

The second artifact this lesson asks for is simpler and lower stakes but just as real: a query that proves a claimed control actually fired, filed alongside the incident or the release. "We rotated the credential" should be checkable, a rotation log entry with a timestamp, not a claim taken on faith.

Produce the artifact.

Pick one custody principle your team currently holds only as a shared belief, something someone would say out loud in onboarding but that has no pipeline check and no reviewed artifact behind it. Write:
The principle, stated in one checkable sentence (not "be careful with prod", something with a pass/fail condition, like "no migration runs without a rollback script committed in the same PR").
Automate or artifact?, decide which lane it belongs in, honestly. If it resists automation, say why.
The concrete mechanism, the actual CI rule, pipeline gate, or checklist template, written out well enough that someone could implement or start using it this week. If it's a checklist, use the pre flight review format above as your starting point and adapt it to your team's actual tools (Postgres vs. Mongo, SQL Server vs. Postgres migrations, a telehealth PHI system vs. a wealth management ledger).
Who checks it, name a role, not a person. "The migration reviewer" survives someone quitting; "ask Priya" does not.

That's the artifact this lesson produces: one principle, converted, with a named checker, not a redesign of your whole team's process in one pass.

Pitfalls.
Automating the easy 80% and declaring victory. CI secret scanning is easy to add and genuinely valuable, but it doesn't touch "was the migration author also the approver" or "did someone actually restore the backup to verify it." The hard to automate principles are usually the ones that matter most in an incident, and they're exactly the ones teams skip because a pipeline gate feels like "real" progress and a checklist feels like paperwork.
Writing the checklist and never revisiting whether people actually fill it out. A pre flight review template sitting unused in a wiki page is the same failure mode as the tribal knowledge it was meant to replace, check that it's attached to real tickets, not just that it exists.
Teaching juniors the words instead of the reflex. Saying "count before you delete" in an onboarding doc teaches vocabulary. A junior only actually installs the reflex by watching a senior engineer visibly run the count, actually pause, actually read the ten rows from before touching anything wider, especially when there's a deadline breathing on them and skipping the pause would be faster. Juniors calibrate their sense of "what's actually required here" from what they see seniors do under pressure, not from what the doc says is required.
Confusing "we have a policy" with "we have a control." A policy that says "production dumps must never leave the production boundary" and a CI job that actually fails the build when it finds an unmasked PII pattern in a staging refresh are not the same thing. Only one of them is checkable during a code review at 2am.
Holding the line inconsistently. If a senior engineer insists on the rollback script for a small migration but hand waves it away during an outage "because this one's urgent," juniors learn that the real rule is "the rule doesn't apply under pressure", which is precisely backwards, since pressure is when the rule is protecting you most.
Treating the credential request to approval time as pure overhead. Segregation of duties (the migration author isn't the approver) and TTL scoped credentials cost real minutes. If those minutes get quietly cut whenever a deadline is close, the control was never real, it was a control that only existed when it was convenient, which is another word for decoration.

Common misconception.
"We're a small team / we all trust each other, so we don't need to formalize this, everyone here already has good instincts."

Good instincts in the people you have today are not a system. They don't transfer to the next hire, they don't survive the founder engineer moving into management, and they give you no way to demonstrate, to an auditor or a new stakeholder in a regulated finance engagement, that custody was actually held rather than assumed. Trust between people on a team today is real and valuable, it just isn't the same thing as a checkable control, and regulated environments in particular will ask you to produce the artifact, not the vibe.
"Automating the easy stuff (secret scanning, CI checks) is basically the same as having a custody culture."

Automation catches the mechanical failures, a committed API key, an unmasked column pattern. It does nothing for the judgment calls: whether the fastest fix under outage pressure is worth the risk to the data, whether this particular pre flight review should really say "not yet." Those live in the pre flight review artifact and in what the senior engineers visibly do when it's inconvenient, no pipeline replaces that.

Holding the line.

Here is where the discipline gets tested, and where this lesson stops being about templates and starts being about what you actually do. Two concrete situations, both realistic, both ones you will face:

The staging refresh that costs two days. A release is close. Someone proposes refreshing staging from a recent production snapshot, unmasked, "just this once, we'll clean it up after," to unblock testing against realistic data. The masked, subsetted version would take two engineering days to build out properly. The honest move is not a flat refusal, "no" without an alternative reads as obstruction, and it will get overridden by someone with more authority and less patience. The honest move is to name the concrete safer alternative and its real cost, out loud, in writing: "Masked refresh is two days. Here's what we can do today instead: subset to the 50 accounts your test plan actually needs, mask just those, ship a smaller but real dataset by end of day, full masked refresh lands day after tomorrow." That's arguable, costed, and credible. It also puts the actual tradeoff on the record, which is the artifact, not a private grumble, a documented alternative with a documented cost, attached to the ticket, that whoever makes the final call is accountable for.

The outage where the fastest fix is a hand typed UPDATE on production. Everything in you wants to just run it, the outage is costing money, people are watching, and the properly reviewed migration path takes twenty more minutes you don't feel like you have. This is exactly the moment manage blast radius was built for: run the with your exact predicate first, even now, especially now, it costs seconds, not minutes, and it is the difference between a hand typed statement that touches the three rows you meant and one that touches three hundred thousand because of a missing WHERE clause under stress. State the honest cost of the extra thirty seconds ("running the count first, then the transaction, then reading it back before commit") against the honest cost of skipping it, because the person whose account balance or medical record is in that table did not agree to have it touched by an uninspected statement typed under pressure, and "we were in a hurry" has never once made that acceptable to the person on the other end of the row.

In both cases the discipline is the same: argue with a concrete safer alternative and an honest cost, never with a bare refusal, and never by silently complying either. A refusal with no alternative gets overridden and teaches nobody anything. Silent compliance teaches juniors that the rule was theater. The credible middle path, cost it, propose the safer route, put it in writing, is what actually gets followed next time, by you and by whoever was watching.

Check yourself.
Your team has a wiki page describing five data custody principles, and everyone agrees with them. Is that a custody culture? Why or why not?

Not yet. Agreement and a wiki page are the tribal knowledge stage. It becomes a culture once each principle has either a pipeline mechanism that enforces it or an artifact (checklist, review record) that gets produced and checked for real work, with a named role responsible for checking it, not just a page people nod at during onboarding.
A migration ran, an incident happened, and when you go looking for evidence anyone thought about custody beforehand, there's nothing, no rollback file, no pre flight review, no row counts. What does that tell you, independent of whether the migration itself was risky?

It tells you the custody discipline had no checkable artifact at all for that operation, which is itself the finding, regardless of how the incident turned out. Even if the migration had gone fine, "we got lucky and left no trace of due diligence" is not a controlled process; it's an uncontrolled one that happened not to fail this time.
Why is "the fastest fix is a hand typed UPDATE on production during an outage" the hardest case for holding the line, rather than the easiest to excuse?

Because outage pressure is precisely when blast radius controls (count first, scope the predicate, inspect before commit) matter most, a missing WHERE clause under stress can turn a three row fix into a few hundred thousand row incident, and it's also precisely when the temptation to skip them, for a plausible sounding reason, is strongest. The controls exist for this moment specifically, not despite it.
A senior engineer skips the rollback script requirement "just this once" during a deadline crunch, then goes back to enforcing it normally afterward. What message did the juniors on the team actually receive?

That the rule is optional under pressure, which is the opposite of what was intended, since pressure is exactly when the rule protects the org most. Juniors calibrate on what seniors do when it's inconvenient, not on what the doc says; one visible exception under stress teaches more than a hundred compliant instances under no stress.
Why does "argue for a concrete safer alternative with an honest cost" beat both a flat refusal and silent compliance when someone proposes an unmasked staging refresh to save time?

A flat refusal with no alternative gets overridden by someone with more authority and less patience, and teaches nobody anything about the tradeoff. Silent compliance completes the risky request and teaches juniors the rule was theater. Naming a costed, concrete alternative ("full masked refresh in two days, or a smaller masked subset today") puts the real tradeoff on the record and gives the decision maker an actual choice, and a paper trail, instead of a binary between "no" and "yes, unsafely."
Your team automates secret scanning in CI and expiring credentials, and calls the custody discipline "done." What's still missing?

The judgment heavy principles that resist automation: segregation of duties on migration approval, the honest cost argument for holding the line under deadline or outage pressure, and the pre flight review's recorded "not yet" decisions. Automation catches mechanical failures; it does not replace the pre flight review artifact or the visible discipline seniors model under pressure, those still have to be built and checked deliberately.

Terms used.

See the dictionary for: custody, blast radius, pre flight review, TTL/time bounded credential, segregation of duties, non production data.

Going deeper.
engineering safely, the broader discipline of building guardrails that don't depend on vigilance, of which custody is one instance.
risk management, how to weigh the cost of a control (like the two day masked refresh) against the risk it prevents, formally.
engineering communication, how to write the costed alternative argument so it lands, rather than reading as obstruction.
code review, where several of these checks (rollback file present, no on sensitive tables) actually get enforced day to day.
design docs adrs, where a converted principle gets written down durably enough to survive the person who converted it.
Within this guide: L09 when it goes wrong.md for what happens when the culture wasn't there and an incident occurs anyway; L01 custody is earned not granted.md to close the loop back to where this guide started.


Part 15. Debug.

Data Custody, Debug Playbook.

This is the "custody has already been breached, or a data operation just went sideways" playbook. It is not a
tutorial on what data custody is (start at index.md and (./lessons/L01 custody is earned not granted.md)
for that), it is the runbook for the twenty minutes after you realize something has gone wrong, and the days
after that.

Engineering guidance, not legal advice. Every disclosure timing claim below is qualitative; check current law and
your organization's counsel before acting on a real incident.

Distinct from (./incident response/ index.md), which owns the general incident lifecycle
(declare, triage, postmortem, comms cadence) from the moment an incident is declared onward. This playbook is
specifically about the moment before that, recognizing that a data custody boundary was crossed, containing it
without destroying evidence, and getting to the disclosure decision honestly. Once declared, hand off to your
org's incident response process.

Failure taxonomy.

Each entry: the signature (how you first notice it) and the first containment move (do this before
anything else, before you start "fixing").

Deleted the source before verifying.

Signature: a migration script ran, TRUNCATE, or an unconditional DELETE against the source
immediately after the copy step, with no verification gate between them, this is the exact failure
(./lessons/L02 never destroy the source.md) exists to prevent. You discover it
when someone asks for a row that used to exist and it isn't in the target either, or the target's row count is
lower than the source ever had.

First move: stop touching both databases. Do not re run the migration "to fix it", if the copy step itself
was flawed, re running against a now empty source makes it unrecoverable. Check whether the source's underlying
storage still has the data recoverable (transaction log, WAL, snapshot, or backup taken before the delete) before
anyone writes to either side again.

An UPDATE without a WHERE.

Signature: row count affected by the last statement is the full table, not the expected subset. This is
usually caught in real time, the terminal echoes "142,857 rows affected" when you expected 40, or discovered
afterward when unrelated records show the same value.

First move: do not run a second UPDATE to try to undo it by hand. If you have an open transaction that hasn't
committed, ROLLBACK immediately and only that. If it already committed, stop and move to point in time recovery
(see Recovery, below) rather than attempting a manual reverse UPDATE, you don't reliably know the prior values
for every row, and a second freehand statement is exactly how a bad situation becomes two bad situations.

A migration that silently truncated.

Signature: the job reported success, no thrown exception, exit code 0, but a numeric or text column is
truncated, a date lost its time component, or a string got cut at a column width boundary. Usually found much
later, in an aggregate that doesn't reconcile or a user complaint about a wrong value. This is precisely why
"the job said success" is not verification (see L02 and
(./lessons/L06 chain of custody in motion.md)).

First move: do not attempt to "correct" the truncated values by guessing or reformatting in place, you may be
destroying the last evidence of what the correct value should have been if the source is already gone. Confirm the
source copy (or backup) still holds the untruncated values before writing anything to the target.

A backfill that double applied.

Signature: a backfill job re ran (crashed and was restarted without an idempotency check, or was manually
triggered twice) and financial or count columns are now roughly double what they should be, or a style
backfill applied twice to the same rows.

First move: freeze the backfill job (kill switch, disable the scheduler entry, revoke its credential if
necessary) before diagnosing scope. Do not run a compensating "divide by two" script until you have confirmed
which rows were double applied, a backfill rarely double applies uniformly, and a blanket correction can
under or over correct rows that were only touched once.

An irreversible operation discovered too late.

Signature: someone finds, days or weeks later, that an operation had no rollback path, a hard delete that
skipped the soft delete step, an in place transform with no snapshot, a pg dump that was never taken before a
schema destroying migration. There is no "first ten minutes" here in the usual sense; the window already closed.

First move: do not pretend a rollback exists. State plainly what was and wasn't preserved, and move directly
to Assessing blast radius to scope exactly what is unrecoverable versus what can be reconstructed from adjacent
systems (audit logs, upstream source of truth systems, replicas that lag behind the change).

A credential committed to git.

Signature: or a scanning tool (Gitleaks, TruffleHog, GitHub secret scanning) surfaces a
connection string, API key, or password in a commit, possibly already pushed, possibly already merged.

First move: rotate the credential first. Do not start with /BFG history rewriting, per
(./lessons/L07 secret custody.md), removing the string from history does nothing to the
credential itself, which is already valid at the issuing system and already held by anyone who cloned or scraped
the repo before the rewrite. Revoke and reissue, confirm the old value is dead (a test call against the old
credential should now fail), then clean history if the org still wants that for hygiene.

Production data copied into staging.

Signature: someone notices real customer or patient names, working emails, or real account balances in a
non production environment, often surfaced by an unmasked value appearing in a screenshot, a test run email
actually delivering, or a routine non prod sensitivity scan (see
(./lessons/L08 non production data.md)) finding a match.

First move: restrict access to the non prod environment immediately (it has weaker controls by design, that
is the whole problem). Do not simply delete the copy yet; you first need to know how long it has been there, who
had access, and whether it left that environment (synced to a developer's laptop, exported to a CSV, logged) before
you can scope the incident.

PII in logs or error reports.

Signature: a log line, error tracking event, or APM trace contains a name, SSN, account number, or full
request/response body with sensitive fields, usually found when reviewing logs for an unrelated bug, or by a
log scrubbing audit.

First move: identify every sink the log line reached, the log aggregator, any downstream export, any
third party error tracking service (this is also a "third party custody is still your custody" case per
(./lessons/L05 completing the list.md)), before deciding whether deletion is even
possible everywhere it landed. Stop the leak at the source (fix the logging statement) as a parallel, not
substitute, action.

An export sent to the wrong recipient.

Signature: a report, CSV, or database extract was emailed, shared via a link, or granted to a person or group
who should not have had access, wrong distribution list, a stale permission on a shared drive, a copy paste
error on a recipient address.

First move: attempt to revoke access at the sharing layer immediately (recall the email if the mail system
supports it, revoke the share link, remove the permission), understanding this may not fully undo exposure if the
recipient already opened or downloaded it. Record exactly what was sent, to whom, and when; this is the first fact
the disclosure decision will need.

Retention blown past.

Signature: a scheduled deletion job silently stopped running (cron disabled, credential expired, job
throwing and alerting nobody), and an audit or a query later shows records older than the documented retention
window still present, in the primary table, in backups, or in an analytics copy.

First move: do not mass delete the overdue records immediately as a reflex, first confirm none of them are
subject to a legal hold or an open dispute that requires their retention despite the policy, and record how long
the retention job had been silently failing (this duration is itself a fact the disclosure decision needs).

The first ten minutes.
Halt the job. Kill the running process, disable the scheduled task, or revoke the actor's active session, whichever stops new writes fastest. Do this before diagnosing root cause.
Revoke the credential, if the operation ran under one that is still live, per the blast radius controls in
(./lessons/L04 manage blast radius.md). A credential that caused unintended writes
should not remain usable while you investigate.
Preserve evidence before cleaning anything up. This is the single most important discipline in this
playbook, and it is the one under the most pressure to skip.

Why preserving evidence comes before cleanup: the access logs, the query history, the exact row set touched,
the timestamp of the first bad write, these are the only record of what actually happened, and they are also
exactly what remediation tends to overwrite. If you restore from backup before capturing the current (bad) state,
you can no longer answer "how many rows were affected" or "was this read by anyone before I noticed." If you
rotate a credential before pulling its access log for the window in question, you may lose the ability to
distinguish "touched by the bug" from "touched by a person." Scoping a breach or a bad migration depends on
evidence that a hasty fix destroys. Capture first:

Only after both are captured do you move to remediation.

Assessing blast radius.

Real queries to answer "what was touched, how many rows, whose data, over what window", the same discipline as
the four step ladder in L04, run in reverse as forensics rather than as a
pre flight check.

The distinction between "exposed" and "actually read" matters enormously to the disclosure decision, a
misconfigured permission that nobody used in the exposure window is a different conversation than one an
unauthorized party queried. Don't assume either way; check the access log.

Recovery.

Three recovery mechanisms, in the order you'd typically reach for them:

Point in time recovery (PITR). For Postgres, this means replaying WAL from a base backup to the timestamp
immediately before the bad write, using pg verifybackup to check the backup's integrity before you commit to a
restore. For MySQL, replaying binlog events after a base backup to the target point in time. (SQL Server also
supports point in time restore via backup chains; the exact mechanics are not asserted here, verify against
current SQL Server documentation before relying on it.) Always restore into a scratch/throwaway instance first, never directly over a live system, compare row counts and spot check known records, and only then decide how to
apply the recovered state back.

Restoring from a verified backup. If you have practiced the restore drill from
(./lessons/L03 every operation is reversible.md), restore into scratch,
compare, tear down, on a schedule, this is a known quantity with a known duration. If you haven't, this incident
is the first time you're finding out whether the backup actually works, which is precisely the "a backup you have
never restored is a hypothesis" trap the lesson warns about. Budget extra time and do not promise a recovery ETA
before the scratch restore has actually succeeded.

Replaying from source. If the bad operation was a migration or copy into a system, and the source of truth
is untouched (this is why L02 insists the source survives), the
cleanest recovery is often to discard the target state entirely and re run the copy correctly, rather than trying
to surgically repair the bad target.

Reconciling after. Whichever path you take, close with the same two phase validation discipline as a normal
migration (per (./lessons/L06 chain of custody in motion.md)): row counts,
checksums on key fields, aggregate sums on money columns, referential integrity, and spot checks of known records,
with every variance traced to a named cause before you call the recovery complete.

The disclosure decision.

Containment is not cover up. The moment you quietly restore the data and don't mention it, a mistake becomes
misconduct, not because the original error was dishonest, but because the decision to stay silent is. The
organization may hold notification obligations (to regulators, to affected individuals, to customers) that rest on
facts only you currently hold, and in several regimes a clock is already running from the moment of discovery,
whether or not anyone else knows yet.

Multiple clocks can run at once, and they don't wait for each other:
GDPR: notification to the supervisory authority without undue delay, and where feasible not later than 72
hours after becoming aware of a qualifying breach.
HIPAA: a 60 day window from discovery for notifying affected individuals, subject to law enforcement delay
requests and any stricter state law.
US state law: all 50 states have their own breach notification statutes with differing deadlines; California
moved to a fixed 30 calendar day deadline effective January 1, 2026, replacing an older "most expedient time
possible" standard, one example of a broader trend toward fixed clocks. Do not assume other states match this;
check the specific state's current statute.

None of the above is legal advice, and none of it is a substitute for actually checking current law and your
organization's counsel for a real incident. The operative practical engineering rule, independent of which
regime ends up applying, is: work to the shortest applicable deadline, and recognize that this is impossible
if the one engineer who knows the facts sits on them.

Who needs to be told, in roughly the order they need to know: your manager or team lead, security/incident response
function, legal/compliance, and, depending on scope, affected customers or regulators, in that order and on
whatever timeline your org's incident process specifies. See (./incident response/ index.md)
for the mechanics of that escalation once declared.

Early honest reporting is the professional standard, not because it minimizes the reporter's discomfort, but
because every hour of delay is an hour a disclosure clock keeps running unaddressed, and because containment
executed by someone with full information is more effective than containment executed by someone hiding what they
did. See (./lessons/L09 when it goes wrong.md) for the fuller argument, and
(./lessons/L10 building a custody culture.md) for why this only works in an
organization where reporting a mistake is survivable.

The hard ones.

A partial restore that leaves the system internally inconsistent. You restore table A to a prior point in
time to undo a bad write, but table B, which has foreign keys into A, or was written by the same transaction
boundary, was not restored, because it wasn't touched by the original bad operation. Now A and B disagree: an
order exists in B pointing to a customer row in A that the restore just removed, or a payment total in B no longer
sums to the line items now present in A. There is often no clean fix, you either restore a wider scope than the
original damage (undoing legitimate writes that happened to B in between) or you accept the inconsistency and
reconcile it by hand, row by row, with the same rigor as a migration reconciliation. Decide this deliberately,
document the tradeoff you chose, and re run referential integrity and business rule checks afterward, don't
declare the restore complete just because the restore command exited zero.

A reversal that itself loses newer writes. The rollback you engineered in advance (per
L03) assumed nothing legitimate had written to the same rows
since the bad operation. If real user activity happened in between, a customer updated their address, a payment
posted, a naive rollback silently discards it. This is why the snapshot into a side table technique from L03
matters: diff the current state against the snapshot before reversing, identify which rows changed after the bad
operation for reasons unrelated to it, and carry those legitimate changes forward rather than blindly restoring
the whole set to its pre incident state.

False trails.
"The job said success, so it's fine." Exit code zero means the process didn't throw, it says nothing about
whether the data is correct. Treat a "successful" run with no independent verification artifact as unverified,
not as evidence of correctness.
"It's probably just the test data, not real customer records." Verify this with a query against your
classification metadata or a direct look at the rows, don't assume based on the environment name or the
table's apparent purpose. Non prod environments accumulate real data more often than anyone expects (see
L08).
"I already fixed it quietly, no need to escalate now." As covered above, this is precisely the containment
vs. cover up line. Fixing it does not retroactively make disclosure unnecessary if a notification obligation was
triggered by the original event.
"Deleting it from git history means it's handled." Only true for the code artifact, never for the
credential itself. If a secret was in the commit, rotation is the fix; history cleanup is hygiene on top.
"We restored from backup, so the incident is over." A completed restore is not the same as a verified
restore. Run the reconciliation pass, counts, checksums, spot checks, before declaring recovery done, and
separately confirm whether anyone read the bad data before the restore, which the restore itself does nothing to
undo.

Prevention that would have caught it.

Map back to the disciplines that, if followed, would have caught or prevented each failure mode above before it
became an incident:
Copy verify then remove with a real verification artifact would have caught the deleted source and
silently truncated cases before the source was gone (L02).
A written rollback script, pasted into the ticket before the operation ran, turns "an UPDATE without a WHERE"
into a five minute recovery instead of a PITR exercise (L03).
The four step ladder, count, sample, transaction scoped 1%, throttled batch, makes an unbounded UPDATE nearly
impossible to run by reflex (L04).
A provenance column and a run log make a double applied backfill detectable immediately, by run ID, rather than
discovered downstream in a reconciliation report (L05).
A named, access controlled staging area with an owner and destruction deadline on every temporary artifact
prevents the CSV in a Slack thread and unowned staging table versions of exposure (L06).
Rotation as a routine, tested calendar habit, not an emergency only response, means a committed credential is
a known, rehearsed drill rather than a first time scramble (L07).
A non prod sensitivity scan that fails the build catches production data in staging before a person stumbles
onto it (L08).
A pre flight custody review and a written disclosure trigger list, prepared before you need them, are what make
the first ten minutes of a real incident look like a rehearsed drill instead of an improvisation
(L09, L10).

See also.
(./lessons/L02 never destroy the source.md), why the source must outlive the
copy, and what "verified" actually means
(./lessons/L03 every operation is reversible.md), engineering the undo
before the do, and the restore drill discipline this playbook's Recovery section leans on
(./lessons/L04 manage blast radius.md), the escalation ladder and scoped
credentials that limit how bad a mistake can get in the first place
(./lessons/L07 secret custody.md), full detail on the rotate first order for a
committed credential
(./lessons/L09 when it goes wrong.md), the fuller lesson this playbook operationalizes
(./lessons/L10 building a custody culture.md), why honest reporting depends
on a culture that makes it survivable
(./incident response/ index.md), the general incident lifecycle from
declaration onward
(./processes/data migration safety/ index.md), the mechanics of
a safe migration, which this playbook assumes as prevention
(./resilience failure handling/ index.md), broader failure handling
discipline beyond data custody specifically


Part 16. Tools.

Data Custody, Tools.

Custody is a discipline, not a feeling, and every tool in this file exists to make one of the ten lessons checkable. None of these tools are unique to this guide, several belong properly to (./secrets management/ index.md), (./processes/data migration safety/ index.md), or (./test data management/ index.md), but a custody holder needs to know which tool answers which question under pressure, so this file is organized around what you're trying to prove rather than product categories.

This is engineering guidance, not legal advice, and not an endorsement of any named vendor, these are named because the category is real and you will meet these names in a regulated shop, not because a specific feature claim was independently verified.

Toolbox at a glance.

The core tools, deeply.

Backup and restore, per engine.

PostgreSQL. pg dump to a file (not a streamed pipe you can't inspect or retain) is the baseline retained artifact for L02's copy then verify discipline. For real point in time recovery, the mechanism is a base backup plus continuous WAL archiving, replayed to any target timestamp. pg verifybackup checks a backup's structural integrity without doing a full restore, cheap enough to run on every backup, not just the ones you're about to rely on.

Power move: pg verifybackup catches a corrupt or truncated backup before the day you need it, which is the only day that matters.
Blind spot: it verifies the backup file is intact, it says nothing about whether the backup is current enough, or whether your WAL archive actually has continuous coverage back to that base backup. A gap in WAL archiving is invisible until you try to replay through it.

MySQL. Base backup plus binlog replay covers PITR the same way conceptually, a base snapshot, then a sequence of committed events replayed forward to the target moment.

SQL Server. SQL Server also supports point in time recovery via full, differential, and transaction log backup chains. Ben works in SQL Server day to day, but the exact mechanics of that chain were not independently re verified for this guide, treat any specific claim about SQL Server PITR as needing a check against current Microsoft documentation before you rely on it in a real incident.

The habit that actually matters more than the mechanism: a backup you have never restored is a hypothesis, not a control. L03 covers the restore drill discipline in depth, restore into a throwaway scratch database on a schedule, compare row counts against a known good reference, spot check a handful of records you can name in advance, then tear the scratch environment down. The tool here is unglamorous: a script that runs the restore, runs the comparison queries, and writes a dated pass/fail line somewhere a second person can see it.

Row count, checksum, and aggregate sum verification.

This is the tool that turns "the job said success" into an actual claim. Four techniques, used together, not as alternatives:

Power move: run all four (counts, checksums, sums, null rates) as one reconciliation query file that lives next to the migration script, not as ad hoc queries someone types once and forgets.
Blind spot: a matching checksum tells you the bytes agree, not that the mapping was correct, two systems can independently checksum match a wrong but consistent transformation if the bug was in the transformation logic both sides trust. Checksums verify transfer integrity, not business rule correctness; you still need referential integrity checks and a few end to end spot checks of records you can name and reason about by hand.

Data diff and reconciliation tooling.

At real scale, hand written comparison queries stop being honest, nobody re runs a 40 line SQL script by hand every deploy. The category here is purpose built data diff tooling that automates row count, checksum, and column level comparison across two data stores, and reports variances instead of requiring someone to notice them. L06 treats automation at scale as mandatory, not optional, for exactly this reason: manual reconciliation neither scales nor stays honest under deadline pressure.

Power move: wiring reconciliation into the pipeline itself (fail the migration job if row counts or checksums don't reconcile) turns "someone should check this" into "the job won't finish until this checks out."
Blind spot: diff tooling reports what differs, not why, you still need someone who understands the transformation rules to look at every reported variance and either explain it or treat it as a real defect. A diff tool that's ignored because "it always flags a few rows" is worse than no diff tool.

Masking, tokenisation, and synthetic data generation.

Three different answers to "this non prod environment needs realistic looking data without holding the real thing," covered in depth in L08:
Masking / obfuscation (Tonic.ai, DATPROF, Broadcom Test Data Manager, Synthesized are active examples of the category), irreversible substitution of realistic fake values for sensitive fields. Right for non prod because it isn't meant to be reversed.
Tokenisation (vault backed), replaces an identifier with a token that maps back to the real value via a vault, for someone with the right access. Standard for payment card numbers; systems that hold only tokens and can't de tokenise or affect the cardholder data environment can be considered out of PCI scope.
Synthetic data generation, statistically representative fake data, generated rather than derived from real records. Increasingly the answer where even masked real data is considered too risky, notably for AI training sets.

Power move: treat masking and subsetting as two separate controls, not one. A fully masked copy of the entire production table is still a minimisation failure if nobody needed the full volume, L05 names least data as its own commitment.
Blind spot: masking a table doesn't mask the copies of that table that already exist, a masking pipeline that runs on the primary refresh does nothing for the CSV a developer exported last quarter, or the log line that captured a raw value before masking ran. This is the "shadow data" problem named in L08: point in time masking doesn't close gaps in logs, analytics tables, or backups.

Database subsetting.

A distinct control from masking: reducing volume, not just sensitivity. A masked copy of ten million rows is still ten million rows of blast radius if a hundred would have done the job. Subsetting tools (several of the same vendors above cover this, DATPROF and Broadcom Test Data Manager both market subsetting alongside masking) select a referentially consistent slice of a database rather than the whole thing.

Power move: subsetting shrinks every other risk multiplicatively, a smaller non prod copy is a smaller thing to leak, a smaller thing to scan, a smaller thing to mask incompletely.
Blind spot: naive subsetting (e.g., ) can break referential integrity across tables if foreign keys aren't respected in the selection, the subset has to be relationship aware or you'll ship a non prod environment full of orphaned rows and broken joins, which developers will "fix" by loosening constraints, which quietly becomes the new normal.

Secret managers and secret scanning.

Storage mechanics belong to (./secrets management/ index.md); this guide's angle, in L07, is that a credential is data you're in custody of and gets the same discipline, checked out for a task, scoped, expiring, not resting anywhere permanent.

The current practiced tooling stack for the scanning side:
Gitleaks, pre commit and CI scanning for secret patterns before they land in a commit at all.
TruffleHog, verified scanning across full git history, including commits that predate the current scanning setup.
GitHub native secret scanning, free on public repos, with partner integrations that auto revoke certain registered token types the moment they're detected.
GitGuardian, enterprise grade governance, dashboards, and incident workflow for organizations that need to prove a secret handling process, not just run one.

Power move: none of this matters without the correction stated hard in L07, deleting a secret from git history (BFG, force push) does not invalidate the credential. It's still valid at the issuing system and already held by anyone who cloned or scraped the repo before cleanup. The order is always rotate first, clean history second.
Blind spot: secret scanners catch what looks like a secret in a diff. They don't catch a credential pasted into a Slack thread, embedded in a screenshot, or sitting in a saved connection profile in a desktop SQL client, the scanning tools cover the git shaped part of the leak surface, not the whole surface.

Audit logging.

Answers the question a custody incident always eventually asks: who read this, and when? L05 names attributable action as its own commitment, individual accounts (never a shared login), session logging, and a query log that can actually answer "who read this patient's record last month?" without someone reconstructing it from memory.

Power move: the value of audit logging is almost entirely in whether it's ever tested before an incident, running the "who read this row last month" query as a drill, not just having the logging enabled and hoping it works when needed.
Blind spot: logging is usually turned on at the row/table level but not at the export or copy level, the log answers "who ran a query touching this table" but not "did that query's result set leave the system," which is the question that actually matters when a copy goes missing.

Transaction scoped SQL clients and the inspect before commit habit.

Not a product, a posture, made real by explicit transaction boundaries with a pause for human inspection between the write and the commit. This is the cheapest, highest leverage tool in this entire file, and it costs nothing but the discipline to type three extra lines.

Power move: this single habit, never running a mutating statement outside an explicit transaction you inspect before committing, closes most of the "one lost clause" failure mode named in L04, because the inspection step is where a missing gets caught while it's still free to undo.
Blind spot: some engines and drivers auto commit by default, and some ORMs abstract the transaction away entirely, the habit only works if you know your tool isn't silently committing for you. Verify the autocommit setting before you trust the pause.

Dry run modes and staging harnesses.

A dry run flag (, a mode that logs intended changes without applying them) and a staging environment that mirrors production closely enough to be a meaningful rehearsal are the tools behind the blast radius escalation ladder in L04: count, then sample, then a small transactional batch you inspect, then a throttled full run with a tested kill switch.

Power move: a dry run mode you actually run, not one that exists in the tool's help text and has never been exercised, turns "I think this will affect about ten thousand rows" into a number you can verify before you commit to it.
Blind spot: a dry run against staging only tells you what would happen to staging's data, if staging is stale, subsetted differently than production, or missing the one edge case row that breaks your query, the dry run passes clean and the real run doesn't. This is why L08's masking/subsetting discipline matters even for staging environments used purely for rehearsal.

Choosing under pressure.

"I have to move this data today, what do I reach for, in what order?"
Scope the credential first, not last. Before you touch anything: read only if you're only reading, scoped to the schema/tenant you actually need, checked out for this task rather than a standing grant. This is cheap to get right at the start and expensive to retrofit after (L04, L07).
Take the retained backup before you write anything. pg dump/equivalent to a file with an owner and a name, not a pipe. This is the artifact that makes "never destroy the source" (L02) actually true rather than aspirational.
Run the count first ladder before the real operation. with your exact predicate, then and actually read the rows, then a small transactional batch you inspect before committing. Don't skip straight to the full run because you're confident, confidence is exactly the condition under which this ladder catches the one clause mistake (L04).
Move through a named staging area, not wherever's convenient. The dump file, the CSV, the export, give it an owner and a destruction deadline the moment it's created, not after (L06).
Verify with more than "the job didn't throw." Row counts, checksums, aggregate sums, null rate comparison, referential integrity, and at least one end to end spot check of a record you can name in advance (L02, L06).
Only then, on a later day, remove the source, gated on the verification artifact existing and a second person being able to independently agree with it (L02).
If the destination is non production, mask and subset before anything real lands there, this is the step that's easiest to skip under deadline pressure and the one regulators and incident post mortems return to most often (L08).

The temptation under a real deadline is to compress this list, skip the dry run, skip the retained backup, "just this once" run the full operation without the sampling step. L10 names this directly: these controls are the first thing proposed for removal near a deadline, and holding the line means naming a concrete, honestly costed safer alternative, not a bare refusal.

Setup that pays rent.

Configured once, these keep paying off on every future operation without anyone having to remember to be careful:
A verified restore drill, on a documented schedule. Restore a real backup into a throwaway scratch database, compare row counts and spot check known records against a reference, tear it down, write down the date and result. This is the only thing that turns "we have backups" from a hope into a fact (L03).
A masked non prod refresh, run automatically on every environment sync. Masking that happens by default on refresh means no developer has to remember to ask for it, and no unmasked production data enters a lower environment by omission (L08).
Secret scanning wired into CI, not just pre commit. Pre commit hooks get bypassed (, a rushed contributor); a CI gate that fails the build on a detected secret is the backstop. Pair it with a documented rotation runbook so a detection actually leads to a dead credential, not just a removed line in history (L07).
A reconciliation query template that ships with every migration. Row counts, checksums, aggregate sums, null rates, referential integrity, as a file next to the migration script, not reinvented from memory each time (L02, L06).
A pre flight custody checklist before any bulk operation or any handoff of production credentials. A short, written list walked through and answered before someone is trusted with access, the artifact that makes "custody is earned" checkable rather than a slogan (L01, L10).

See also.
(./processes/data migration safety/ index.md), the runbook mechanics of a safe migration; this guide owns the custody ethic and the auditable record, not the step by step procedure.
(./secrets management/ index.md), where and how secrets are actually stored and rotated; this guide covers the posture of holding one.
(./test data management/ index.md), the broader discipline of non production data, of which masking/subsetting/synthetic generation are the tools.
(./database migrations schema evolution/ index.md), schema change mechanics, distinct from the data custody questions this guide covers.
(./data privacy pii lifecycle/ index.md), what PII is and how it moves through its lifecycle, prerequisite context this guide assumes rather than re teaches.
(./privacy compliance law/ index.md), the legal regimes (GDPR, HIPAA, PCI) referenced throughout; this guide treats them qualitatively, not as legal advice.
(./incident response/ index.md), handling from the moment a custody incident is declared onward; L09 covers only the recognition and containment moment before declaration.


Part 17. Dictionary.

Data Custody, Dictionary.

Terms for the ethic and operating discipline of holding other people's data: the commitments you make to earn
credentials, the artifacts that prove you're keeping them, and the behaviours expected of you while you hold
access. For what PII is and how it flows through a system, see
data privacy pii lifecycle. For the legal regimes, see
privacy compliance law. For where secrets physically live, see
secrets management. For the mechanics of a safe migration, see
processes/data migration safety.

Custody & duty of care.

Attributable action.

Every read or write against sensitive data traces to a named individual account, not a shared login or a service
account three people know the password to. It exists so "who read this patient's record last month" has a real
answer instead of a shrug. The common failure is a shared admin credential used by a whole team, which makes
every access anonymous by construction. Practice: query session/audit logs for a specific record and confirm
a named person, not a role, comes back.

Access grant.

The technical record (an IAM policy row, a database role assignment) that permits a specific action, the
mechanical half of custody, as opposed to the trust half. An access grant proves you can; it says nothing about
whether you should still have it. See authorization for the mechanics of granting
and revoking.

Audit log.

The append only record of who accessed what and when, the raw material any "who read this record" question is
answered from. It only functions as a control if someone actually reviews it periodically, an audit log nobody
reads is a compliance artifact, not an operating one.

Credential.

The specific key, token, or password that exercises an access grant. Distinguishing credential from grant matters
because a credential can leak independently of the grant it represents being revoked, see
secrets management.

Custody.

The state of holding access to data that belongs to someone else, not ownership, a temporary trust relationship
that must be continuously justified. It is distinct from access (a technical grant) because custody implies duty
of care even when no one is watching. People conflate "I have permission" with "I am trusted," and the gap between
the two is where incidents happen. Practice: for any system you can query, be able to state in one sentence
why you still need that access today.

Custody statement.

A short written artifact describing what data a person or job can touch, why, and for how long, reviewed and
corrected by the grantor rather than self certified. It exists to convert an assumed permission into an examined
one. The mistake is writing it once and never revisiting it as the job's scope changes.

Grantor.

The person or team responsible for approving and periodically re justifying an access grant, the one who signs
off on a custody statement rather than the requester self certifying it. Naming a grantor is what stops "I
requested it" from silently becoming "I'm entitled to it."

Duty of care.

The obligation to act in the data subject's interest even in the absence of a technical control stopping you, no browsing records out of curiosity, no "just to look," no screenshot into Slack for a laugh. It is
what custody adds on top of authorization: authorization says you can, duty of care says what you do with
that. See L01.

IAM policy.

The technical machinery (roles, permissions, scopes) that implements an access grant in a cloud or database
platform. It is the concrete artifact behind the abstraction "custody", precise, auditable, and reviewable, but
not itself a substitute for the judgment custody requires.

Least privilege.

Granting only the access required for the current task, not the access that would be convenient for future
tasks. It bounds blast radius before an incident happens rather than containing it after. The common drift is
"just give them admin, it's easier", convenient once, expensive at audit and at incident time.

Narrowest surface, shortest time.

The operating target for any credential: the smallest set of tables/columns/rows, held for the smallest window,
not the broadest grant that would save a future ticket. It reframes access as a liability accepted, not a reward
earned. Practice: when requesting access, name the expiry date in the same request as the scope.

Row level empathy.

Remembering that "the row" is a named person's treatment on a date, or their net worth and dependants, not an
abstract record. It exists to keep the discipline motivated by something other than fear of audit. The failure
mode is treating PHI or financial data as "just data" once you've seen enough of it that it stops feeling personal.

Standing access.

A grant that persists indefinitely once given, with no built in expiry, the default pattern most systems ship
with, and the opposite of checked out access. Standing access is the reason old employees, old contractors, and
old integrations so often turn up still able to reach production long after anyone remembers why.

Pre flight custody review.

A written checklist walked through with someone before they are handed production credentials for the first time,
ending in a recorded decision rather than an informal verbal okay. It is the concrete moment custody is actually
granted, made auditable after the fact. See L10.

Trust as track record.

Trust is an inference other people draw from your demonstrated behaviour over time, not a permission that gets
granted once and then persists. It is the reason custody must be re earned continuously rather than assumed from
a past grant. See L01.

Reversibility & recovery.

Append only / corrections row model.

Instead of updating a value in place, insert a new correcting row and preserve the old one, the way financial
ledgers record adjustments. It makes "what did this look like at time T" answerable without a backup restore.
The common bug is UPDATE in place designs where the previous true value is simply gone.

Backup restore drill.

Actually restoring a backup into a scratch database on a documented schedule, comparing row counts and spot checking
known records, then tearing it down, as opposed to trusting that a backup job existed and "probably" succeeded.
A backup you have never restored is a hypothesis, not a control. Practice: the drill produces a dated log entry
with duration and pass/fail, not just a job success email. See L03.

Idempotent operation.

An operation that produces the same end state no matter how many times it's run, re running a failed migration
step doesn't double insert rows or corrupt totals. Idempotency is a cheap form of reversibility insurance: it makes
"just run it again" a safe response to an ambiguous failure rather than a new risk.

Kill switch.

A tested, reachable mechanism to stop an in flight batch operation immediately, distinct from a dry run mode
(which never applies changes at all). It exists because "we can always Ctrl C it" is not the same as a switch
someone has actually exercised under pressure. Practice: the kill switch has a rehearsal log entry, not just
a design doc mention.

Point in time recovery (PITR).

Restoring a database to an arbitrary past timestamp rather than only to the last full backup, by replaying a
continuous change log (Postgres: base backup plus WAL archiving; MySQL: base backup plus binlog replay) forward
to the target time. It is the mechanism that makes "restore to 10:47am, one minute before the bad deploy" possible
instead of "restore to last night." pg verifybackup checks a Postgres backup's integrity without a full restore.
SQL Server PITR mechanics are not asserted here, verify before relying on them.

Restore verification.

Confirming a restored database actually matches expectation, row counts, known record spot checks, rather than
treating "the restore command exited zero" as proof. It is the same verification discipline as a migration applied
to the recovery path instead of the forward path.

Reversible operation.

A change engineered from the start with a known, written undo path, as opposed to one where reversibility is
discovered (or not) after something goes wrong. The undo is designed before the do, not improvised during a
crisis. Practice: if you cannot write the rollback command sequence, the operation isn't ready to run.
See L03.

Restore into scratch.

The specific technique of restoring a backup into a disposable, throwaway database (never production, never a
shared staging box) so a verification drill can compare counts and spot check records without risking the
restored copy becoming a new, uncontrolled surface itself.

Rollback script.

The literal command sequence that undoes an operation, written and pasted into the ticket alongside the operation
itself, before either runs. It converts "we could roll this back if needed" from a hope into a checkable artifact.

Snapshot to side table.

Copying the primary keys and current values of rows about to be touched into a side table before mutating them,
so the undo becomes a join back from the snapshot rather than a from scratch reconstruction. It is a cheap daily
habit that covers most ad hoc corrections without needing a full PITR restore.

Soft delete.

Marking a row deleted (a flag, a timestamp) rather than removing it, with a separate, later, boring job doing the
actual hard delete on a schedule. It buys a recovery window for the common "oops, wrong row" case at near zero
cost. The mistake is never running the hard delete job at all, which quietly turns "soft delete" into "no delete
policy," clashing with retention obligations.

Transaction boundary.

The explicit BEGIN/COMMIT wrapping around a write, with a deliberate pause to inspect results before committing, as opposed to autocommit statements that are permanent the instant they run. It is the cheapest reversibility
control available and should be the default posture for any hand run mutation against production.

Recovery point objective (RPO).

The maximum acceptable amount of data loss, measured as time, if a restore is needed, "we can lose up to 5
minutes of writes", which determines how frequent your backups or WAL archiving need to be. It is a design
input to a reversibility strategy, not a number you discover after an incident.

Verified (as a technical term).

"The job said success" means only that nothing threw an exception, it is not verification. Real verification is
independent measurement of both sides of a copy: row counts per table/partition with variances traced to a named
transformation rule, checksums on key fields, aggregate sums on money columns, null rate comparison, referential
integrity on the target, and spot checks of known records. Practice: nothing is deleted from a source until a
verification artifact exists that a second person could independently agree with. See
L02.

Blast radius & scoping.

Batch throttling.

Applying a bulk change in bounded chunks with a pause and a stop condition between them, rather than one
unbounded statement, so an unexpected effect is caught at chunk 3 instead of discovered after chunk 400. It is the
last rung of the count select transact batch escalation ladder.

Blast radius.

The scope of damage a single mistake, a missing WHERE clause, an over broad credential, an unscoped migration, can reach. and are one dropped clause apart; managing
blast radius means the second version is structurally impossible, not merely unlikely because everyone intends to
be careful. See L04.

Blast radius drift.

The gradual, undocumented widening of what a credential or role can reach as tickets accumulate exceptions, "just
for this one migration" grants that never get revoked. It is why blast radius needs periodic re audit, not a
one time scoping exercise at role creation.

Checked out access.

Time bounded credential issuance for a specific task, expiring automatically, as opposed to a standing grant that
persists after the task is done. It shrinks the window an over broad credential is exploitable and forces the
"why do I still have this" question to answer itself via expiry.

Containment (structural).

Designing limits so a mistake cannot reach beyond a boundary, a scoped role, a tenant filter, a dry run mode, rather than relying on the operator's attentiveness in the moment. Structural containment holds when someone is
tired, rushed, or wrong about their own certainty; attentional containment does not.

Count select transact batch ladder.

The four step reflex before any bulk mutation: with the exact predicate, then and
actually read the rows, then run against roughly 1% inside an explicit transaction and inspect before commit, then
batch the remainder with a throttle and a stop condition, recording the count at each step. Practice: the
ticket or session log shows all four numbers, not just the final one. See
L04.

Dry run mode.

An execution path that logs the changes an operation would make without applying them, used to sanity check
scope before committing to a real run. It is distinct from a transaction rollback, a dry run never touches the
database at all.

Environment scoped credential.

A credential valid for exactly one environment (dev, staging, prod), so a configuration mix up cannot accidentally
point a job meant for staging at production. It is a structural fix for a class of incident that no amount of
carefulness prevents once the config is wrong. See environments.

Read only role.

A database role granted SELECT and nothing else, used whenever the task is inspection, not modification. It
removes an entire category of accidental mutation incident by making the mutating statement fail at the
permission layer rather than depending on the operator never typing UPDATE by habit.

Schema/tenant scoped credential.

Access restricted to one schema or one tenant's rows rather than the whole database, so a mistake in one tenant's
migration cannot touch another tenant's data. See multi tenancy.

Scoped credential.

Any credential deliberately limited along one or more axes, role (read only), environment, schema, or tenant, as opposed to a broad, general purpose credential reused across contexts because provisioning a narrower one felt
like extra work. Scoping is the single highest leverage blast radius control because it fails closed by default.

Segregation of duties.

The migration's author is not its approver, a second person reviews and signs off before a production affecting
change runs, particularly load bearing in regulated finance contexts. It exists because self review misses the
same blind spots that produced the mistake in the first place.

Removal first pressure.

The predictable pattern where blast radius controls (a scoped role, a batch throttle, a dry run) are the first
thing proposed for removal when a deadline is tight, on the reasoning that they're slowing things down. Naming this
pattern explicitly is what lets a team recognize and resist it in the moment instead of rationalizing the removal
case by case.

Data classification & minimisation.

Anonymisation.

Irreversible removal of identifying information with no key that could ever re link the data to a person, which
takes the data fully outside GDPR's scope. It is a much higher bar than pseudonymisation and is frequently claimed
without being achieved, several EU supervisory authorities have taken enforcement action over data labelled
"anonymised" that was still technically re identifiable. See L05 and
privacy compliance law.

Data classification.

Labeling data by sensitivity tier (public, internal, confidential, restricted/PHI) so handling rules, who can
access it, where it can be copied, what masking it requires, attach to the label rather than being re decided
per system. Without classification, "is this sensitive" gets answered inconsistently by whoever happens to be
touching the table that day.

Data inventory.

A maintained catalog of where sensitive data physically lives, which tables, which exports, which backups, which
downstream copies, as opposed to knowing it only for the systems currently top of mind. It is the prerequisite
for answering "did shadow data leak anywhere" with evidence instead of a guess.

De identification (HIPAA).

Removing or transforming PHI so it no longer identifies an individual, via two recognized pathways: Safe Harbor
(remove 18 defined identifier categories, plus no actual knowledge the remainder is re identifiable) or Expert
Determination (a qualified expert formally certifies re identification risk is very small). HHS OCR itself
acknowledges neither pathway eliminates risk, de identification is risk reduction, not risk elimination. This is
engineering guidance, not legal advice; consult counsel for a specific determination.

Explicit column list.

Naming the exact columns a query or export needs, rather than, especially against PHI or account
tables. It is the smallest, cheapest instance of least data practice and doubles as documentation of intent in
the ticket. Practice: grep migration and export scripts for against sensitive tables as a review
gate.

Lawful basis.

The specific legal justification (consent, contract, legitimate interest, etc.) that permits processing a piece
of personal data for a particular purpose. Analytics on treatment data is a different purpose from delivering
treatment, and a lawful basis for one does not automatically cover the other. See
privacy compliance law for the regimes themselves.

Least data.

The commitment to touch, copy, and retain the minimum data needed for the task at hand, treated as a control, not
an optimisation. It shows up as explicit column lists, subsetting instead of full copies, and questioning "we
might need it later" as a justification for broader access.

Minimisation.

The general principle (GDPR Art. 5) that only the data necessary for a stated purpose should be collected,
processed, or retained. It is the umbrella term that least data, subsetting, and purpose limitation all sit under.

Provenance.

Metadata recording where a row came from and how it got here, source system, source id, load run id on
migrated rows, plus a run log mapping each run to an operator, timestamp, and script version. It is what lets you
answer "which migration put this value here, and can I trust it" months later. Practice: a migrated row
without provenance columns is a review blocking gap, not a style preference.

Pseudonymisation.

Replacing identifiers with a token or pseudonym that can be reversed with additional information held
separately (GDPR Art. 4(5)). Pseudonymised data remains personal data and stays fully in scope of GDPR, it is
not a substitute for anonymisation and should never be described as "no longer personal data." See
L05.

Purpose limitation.

Data collected for one stated purpose should not be silently repurposed for another without a fresh lawful basis, treatment data used for treatment is not automatically cleared for a marketing analytics pipeline. It is the
principle that makes "we already have the data" an insufficient justification on its own.

PAN (primary account number).

The full card number on a payment card, the specific data element PCI DSS scope, tokenisation, and masking rules
in the finance domain are built around. Naming it precisely matters because "financial data" as a category is
too broad to write a control against.

Subsetting.

Reducing the volume of copied data (a sample, a date range, a small tenant set) as a minimisation control in its
own right, distinct from masking (which reduces sensitivity, not volume). Combined, masking plus subsetting is the
current bar for defensible non prod copies; masking alone is no longer treated as sufficient. See
L08 and test data management.

Movement & integrity.

Aggregate sum check.

Comparing the sum of a numeric column (a money total, a count total) between source and target as a
verification technique, a cheap check that catches whole classes of transformation bugs a row count alone
misses. Practice: run it on every money column in a financial migration before the source is retired.

Checksum / hash total.

A SHA 256 (or similar) hash computed over a data block or over concatenated key fields, compared between source
and target to detect any byte level divergence that a row count would miss. It is the strongest single integrity
signal available and should be part of any migration's reconciliation pass.

Business rule validation.

Checking migrated data against domain specific rules beyond generic integrity checks, a claim's paid amount
never exceeds its billed amount, a patient's discharge date never precedes admission. It catches errors that
counts, checksums, and null rates all pass but that a domain expert would immediately spot.

Chain of custody (in motion).

The auditable record of every place data touched while moving between systems, a dump on a disk, a staging
table, an S3 object, a CSV in a Slack thread, each one a full fidelity copy carrying none of the original's
access controls unless deliberately given them. See L06.

Continuous checks (during migration).

Live monitoring while a migration runs, running counts, incremental checksums, schema drift detection, and an
all or nothing batch commit/rollback, as opposed to only checking at the end. It catches a failure while the
source is still intact and the fix is cheap, rather than after the source has already been retired.

Copy verify remove.

The three separately runnable steps that replace a single fused MOVE: copy the data, independently verify it,
and only later, on a different day, gated on the verification artifact, remove the source. Splitting these
three steps is what creates the window in which disagreement between the two copies is still detectable. See
L02.

Movement record.

The artifact documenting a real data transfer end to end: what moved, through what staging points, verified how,
and with a timestamped destruction confirmation for every temporary copy created along the way. It is the
deliverable that makes a migration auditable after the fact, not just successful at the time.

Named staging area.

An access controlled, encrypted location designated in advance as where migration artifacts live, replacing
"wherever was convenient" (a laptop, a personal cloud folder, an ungoverned bucket). Every temporary artifact
placed there gets an owner and a destruction deadline at creation time.

Null rate comparison.

Comparing the percentage of NULLs per column between source and target, a silently failed type coercion or a
broken join often shows up as a column suddenly 30 40% NULL in the target when the source had none. It is a cheap
check that catches failures a row count or a checksum on other columns would not.

Referential integrity check (post load).

Confirming foreign key relationships still resolve correctly in the target after a migration, that every
child row's parent actually exists, since a naive copy can silently orphan rows the source's constraints would
have caught. It should run as part of every reconciliation pass, not just be assumed from "the load didn't error."

Reconciliation pass.

A full post migration verification sweep covering row counts, checksums, aggregate sums, null rates, and
referential integrity, distinct from the continuous checks that run during migration (live counts, schema drift
detection). Two phase validation, continuous during, full reconciliation after, is the current norm; manual
reconciliation alone doesn't scale and introduces human error at any real volume.

Row count comparison.

Counting rows per table (and per partition, for large tables) on both sides of a migration and tracing every
variance to a named, explicit transformation rule (a dedup step, a filter) rather than leaving it unexplained.
An unexplained variance is a blocking finding, not a footnote. See
L02.

Schema drift detection.

Monitoring for the source schema changing mid migration (a column added, a type altered) so a long running
transfer doesn't silently start dropping or mistyping data partway through. It belongs to the continuous checks
half of two phase validation.

Staging table.

An intermediate, purpose built table a load lands in before being validated and promoted into its final target, distinct from an ungoverned "temp" table someone created ad hoc and forgot about. Anything landing outside a named
staging area is, by definition, an unowned copy.

Spot check (known record).

Manually tracing a small number of specific, recognizable records end to end from source to target and confirming
every field matches, as a sanity check that automated aggregate checks can miss (a systematic but averages out
error, for instance). It is cheap, fast, and catches a different failure class than the statistical checks.

Secret custody.

Credential rotation.

Replacing a secret's value at the issuing system on a routine calendar schedule, not only in response to an
incident. An organization that only rotates during incidents has never proven its rotation path actually works,
and discovers the broken downstream dependency at the worst possible time. See
L07 and secrets management for storage
mechanics.

GitGuardian / Gitleaks / TruffleHog / GitHub secret scanning.

The current practiced tooling stack for secret detection: Gitleaks (pre commit and CI scanning), TruffleHog
(verified scanning across full git history), GitHub's native secret scanning (free on public repos, with
partner auto revocation for registered token types), and GitGuardian (enterprise governance and incident workflow
in regulated orgs). Naming these is descriptive of the category, not an endorsement of any single vendor's
completeness.

Hardcoded secret.

A credential committed literally into source, config, or a notebook rather than fetched from a vault at runtime, the specific pattern secret scanners hunt for. GitGuardian's 2026 report cites roughly 29 million hardcoded
secrets pushed to public GitHub in 2025, a 34% year over year increase, illustrating this is a widespread and
worsening pattern, not a rare mistake.

History scrubbing (BFG / filter repo).

Rewriting git history to remove a leaked secret string, followed by a force push. It removes the string from the
repository and does nothing to the credential itself, which stays valid at the issuing system and is already
held by anyone who cloned or scraped it before the scrub. Rotation always comes first; history cleanup is
secondary cleanup, not the fix. See L07.

Secret as data.

The principle that a production credential is itself sensitive data under custody, not merely an implementation
detail, it never comes to rest on a laptop (not in, a saved connection profile, shell history, or a synced
password manager note), and is checked out scoped and expiring for a task rather than held indefinitely.

Unrevoked leak.

A secret that leaked and was detected but never actually rotated, still valid at the issuing system despite the
exposure being known. GitGuardian's 2026 report found 64% of secrets confirmed valid in 2022 were still unrevoked,
which is the concrete evidence that rotation, not detection, is the real gap in most organizations' response.

Verified scanning.

Secret scanning that confirms a discovered string is actually a live, valid credential (as opposed to a
false positive prone pattern match), which is what lets an organization prioritize response instead of drowning in
noise. TruffleHog's verification step against live token endpoints is the current example of this category.

Non production data.

Masking.

Irreversible substitution of realistic looking fake values for sensitive fields (names, emails, account numbers),
appropriate for non prod copies since it is not meant to be reversed. Masking alone, without subsetting or a
documented justification for any real data retained, is no longer treated as sufficient for a defensible non prod
copy, see subsetting. See L08.

Lower environment.

Any non production environment, dev, staging, QA, a demo instance, characterized by weaker auth, broader
developer access, looser network exposure, less monitoring, and longer lived data snapshots than production
carries. It is treated as a distinct risk tier precisely because those weaker controls sit behind the same
sensitive records production holds.

Non production sensitivity scan.

An automated check of a lower environment for patterns matching real personal data (SSNs, emails, PANs), run
continuously rather than as a one time point in time review, because shadow data, PII leaking into logs,
analytics tables, or backups, accumulates between reviews. Practice: the scan fails the build or raises an
alert; it is not a manual quarterly spreadsheet exercise.

Shadow data.

Sensitive data that has leaked outside its intentionally scoped boundary, into logs, analytics tables, backups,
or non prod copies, that an annual point in time scope review will not catch because it accumulates continuously.
PCI DSS 4.0.1 moves toward requiring ongoing scope validation rather than a single yearly snapshot, phased in
through 2025 2026.

Synthetic data.

Statistically representative but entirely fabricated records generated to stand in for real data, used when even
masked real data carries too much risk, increasingly the answer for AI training sets. It carries no re identification
risk by construction, unlike masking or tokenisation, which both start from real records.

Test data management.

The overall discipline of provisioning realistic enough data for lower environments without exposing real
production records, the umbrella that masking, synthetic generation, tokenisation, and subsetting all serve as
techniques under. See test data management for the full practice.

Tokenisation.

Replacing an identifier with a token that maps back to the real value via a vault, reversible only for holders of
vault access, the standard treatment for payment card numbers (PANs) and the basis for PCI scope reduction:
systems holding only tokens, with no de tokenisation capability and no ability to affect the cardholder data
environment, can be considered out of PCI scope.

Retention & deletion.

Checkable principle.

A custody commitment phrased as something a specific command, query, or artifact can confirm, "the undo script is
in the ticket," not "be careful with production." Checkable principles are what survive team turnover and scale
past the people who were trained on them personally; unchecked principles decay into vibes. See
L10.

Deletion job (auditable).

A scheduled process whose output shows exactly what it deleted, including from backups, exports, logs, analytics
copies, and search indexes, as opposed to a job whose only evidence is that it ran. Practice: the job's log
is itself retained as proof of what left the system and when.

Data lifecycle (custody sense).

The full path a piece of data travels from creation through every copy, backup, and export, to eventual deletion, the scope a retention schedule and a deletion job must both cover to be meaningful. See
data privacy pii lifecycle for the detailed lifecycle model itself.

Retention schedule.

A written, per data class policy stating how long a category of data is kept before deletion, covering primary
tables and every downstream copy (backups, exports, analytics, logs). Its absence is the most common reason "right
to be forgotten" requests fail silently against denormalised copies nobody remembered existed.

Retention gap.

The mismatch between a written retention schedule and what a deletion job actually reaches, commonly, a policy
covering the primary table while backups, exports, and analytics copies quietly outlive it. Naming the gap
explicitly is what turns "we have a retention policy" into "we have a retention policy that works."

Right to be forgotten (operational).

The requirement that a deletion request actually reach every copy of a person's data, denormalised tables,
search indexes, cached exports, analytics warehouses, not just the primary record. It is an operational
completeness problem as much as a legal one; a deletion that only touches the source table is not a deletion.

Third party custody.

Data held by a vendor, subcontractor, or downstream processor on your behalf is still your custody obligation, "the vendor has it, not us" does not transfer responsibility for how it is protected or how deletion requests
are honoured. It requires the same retention, minimisation, and deletion guarantees applied contractually as you'd
apply internally.

Incident & disclosure.

California 30 day rule (2026).

California's breach notification statute moved to a fixed 30 calendar day deadline for notifying affected
individuals, effective January 1, 2026, replacing the older "most expedient time possible" standard, cited here
as an example of the broader trend toward fixed deadlines, not as a complete summary of state law. Other states'
specific deadlines are not enumerated here; check current statute for the applicable jurisdiction. This is
engineering guidance, not legal advice.

Containment (incident).

Stopping an in progress mistake and preserving system state, including access logs establishing what was and
wasn't read, without starting uncoordinated "fixing," because remediation can destroy the evidence needed to
scope the incident. It is distinct from cover up: containment pauses further damage, it does not mean staying
quiet about what already happened. See L09 and
incident response for handling from declaration onward.

Disclosure trigger list.

A written, pre prepared list of the conditions that would obligate breach notification, drafted before an
incident rather than improvised during one, so the person who discovers a problem already knows whether the clock
has started. Practice: write it and rehearse the literal first sentence you'd say to report a mistake, before
you ever need to say it.

Exceeding custody.

The moment you touch data you weren't authorised to touch, in a way or volume you didn't intend, including quiet
versions like a query returning more rows than expected or an export landing in the wrong bucket. Recognizing this
moment honestly, rather than rationalizing it as within scope, is the first step of the incident response; see
L09.

Discovery (breach).

The moment an organization becomes aware a breach occurred, the event that starts most notification clocks (HIPAA's
60 days runs "from discovery," not from when the breach happened). Delaying the moment you tell anyone what you
found is functionally delaying discovery for the whole organization, which is why individual silence is
consequential.

GDPR 72 hour notification.

The commonly cited GDPR trigger: notify the relevant supervisory authority without undue delay and, where
feasible, no later than 72 hours after the controller becomes aware of a qualifying breach. It is one of several
notification clocks that can run simultaneously across jurisdictions on a single incident. Engineering guidance,
not legal advice.

HIPAA 60 day notification.

The HIPAA mandated window, 60 days from discovery, for notifying affected individuals of a breach involving
PHI, subject to law enforcement delay requests and any stricter applicable state law. It runs alongside, not
instead of, other jurisdictions' clocks that may also apply to the same incident.

Incident survivable reporting culture.

An environment where reporting your own mistake is met with support rather than punishment, which is the actual
precondition for early honest reporting happening at all. Without it, the disclosure trigger list and the
notification clocks are moot, nobody speaks up in time to start them. See
L10.

Multiple simultaneous clocks.

The situation where a single incident can trigger several independent notification deadlines at once (GDPR,
HIPAA, and one or more US state statutes), each with its own timer and trigger condition. The practical operating
rule is to work to the shortest applicable deadline rather than resolve which regime "wins."

Quiet restoration (anti pattern).

Fixing a mistake and not telling anyone, on the reasoning that no harm resulted, this converts an honest error
into misconduct, because the organization may hold notification obligations resting on facts only the engineer who
found the problem has. The bright line is: containment is not the same thing as staying silent.

Legal adjacent vocabulary.

Breach (operational sense).

An event where data was accessed, disclosed, or altered outside its intended authorization or purpose, the
operational trigger that starts an incident response and potentially a notification clock, regardless of whether
it was malicious or accidental. Engineering guidance, not a legal definition; consult counsel for whether a
specific event legally qualifies.

Controller / processor.

GDPR's terms for who determines the purposes of processing (controller) versus who processes data on the
controller's behalf (processor), a distinction that matters because obligations, including breach notification
duties, differ by role. Engineering guidance only; specific role determination is a legal question.

Custody discipline.

The complete set of commitments this guide organizes around, don't destroy the source, keep operations
reversible, manage blast radius, and the rest of the completed list, treated collectively as the standard you
demonstrate to earn and keep production access. See L05 for the full set.

Engineering guidance vs. legal advice.

A standing caveat applied throughout this guide: statements about GDPR, HIPAA, PCI, or breach notification
describe qualitative engineering practice and widely cited figures, not a legal opinion on any specific
organization's obligations. Specifics always require your own counsel's review.

Data subject.

GDPR's term for the individual a piece of personal data is about, the person whose consent, rights, and
notification interests the whole custody discipline exists to protect. Keeping this word in view is a check
against treating a "row" as an abstraction.

Personal data (GDPR sense).

Any information relating to an identified or identifiable natural person, deliberately broader than "PHI" or
"PII" as informal shorthand, and the term that determines GDPR applicability. Pseudonymised data still qualifies
as personal data; only true anonymisation removes it from this category. See
privacy compliance law.

PHI (in a custody context).

Protected Health Information, the category of data whose custody obligations this guide grounds heavily in,
given telehealth as a recurring example. What PHI legally covers and its full lifecycle are owned by
data privacy pii lifecycle and
healthcare telehealth engineering; this guide covers only how you
behave while holding it.

Third party governance.

Contractual and technical controls extended to a vendor or subcontractor holding your data on your behalf, audit rights, encryption requirements, deletion SLAs, the mechanism that makes "third party custody is still
your custody" enforceable rather than aspirational.

Regulated finance custody.

The wealth management/financial services analogue to PHI custody, net worth, account, and dependant data carrying
comparable sensitivity and comparable segregation of duties expectations. See
wealth management domain for the domain itself.
