# L04 — Care Programs and Enrolment

> **The junction, not the patient, holds the truth**: everything about *this* program stay of *this* person hangs off the enrolment record, because the same patient can be enrolled in five programs at once, and each one needs its own story.

**Tier:** Intermediate  ·  **Lesson handle:** Model a diabetes-management program from candidate sourcing through eligibility, enrolment, team assignment, and goal tracking — and be able to say, for every fact you store, which object it hangs off and why it isn't the Person Account.

---

## Intuition

Think about a gym that also happens to run a corporate wellness plan, a physical-therapy referral track, and a smoking-cessation course. All three programs share the same building, the same front desk, and — crucially — some of the same members. A member enrolled in the wellness plan and also referred to physical therapy is one person, but they have two entirely separate folders at the front desk. The wellness folder tracks their weigh-ins and their employer's subsidy tier. The PT folder tracks their referring physician, their session count, and their discharge criteria. If the front desk clerk filed all of that under one folder — "this member" — the PT intake information would get mixed up with the wellness program's employer subsidy data, and neither folder would make sense on its own.

Care Program Management in Health Cloud is built exactly this way. `CareProgram` is the offering — the wellness plan, the PT track, the cessation course. It is not tied to one patient; it is a template of activities an employer, insurer, or health system makes available to a population. `CareProgramEnrollee` is the individual folder — one per person, per program, per enrolment. That is the load-bearing idea of this lesson: the enrollee record, not the Person Account, is where program-scoped facts live. Ask "which program is this weigh-in for?" and the answer has to come from which enrollee record it's attached to, not from the patient record, because the patient record doesn't know which program you mean.

This is also the most CRM-shaped corner of Health Cloud. If you've worked in Sales Cloud or Service Cloud, `CareProgramEnrollee` will feel like an Opportunity or a Case — a stateful record that a person moves through a lifecycle, gets assigned a team, accrues activity against, and eventually closes out. The vocabulary is clinical (enrolment, care team, goals), but the shape underneath — junction object, eligibility screening, team assignment, lifecycle stages — is standard CRM engineering. This is deliberate: much of what a care program actually needs to do (track who's in, who's serving them, whether they're hitting milestones, whether they should graduate or drop out) is a relationship-management problem wearing a clinical coat.

## What's actually happening

### CareProgram: the offering, not the participant

`CareProgram` represents a defined set of activities — therapy, financial assistance, education, wellness/fitness — offered to participants by an employer or insurer. It's the catalog entry: "12-Week Diabetes Management Program," "Smoking Cessation Track," "New Parent Financial Assistance." A given `CareProgram` exists once, independent of who's in it. It defines what the program *is*, not who's currently doing it.

Programs are commonly organized with a `CareProgramPlanTemplate` — a reusable shape for the plan of care participants follow inside the program (what phases, what checkpoints) — so that every enrollee in "12-Week Diabetes Management" starts from the same structured plan rather than a blank page. Programs can also carry a `CareProgramCampaign` association, which is the visible seam into standard Salesforce Campaigns: a program can be the thing a marketing or outreach campaign is driving people toward.

### CareProgramEnrollee: the junction that carries the truth

`CareProgramEnrollee` is the object that represents one participant enrolled in one program. It is the junction — conceptually similar to how an `OpportunityContactRole` or a course-enrolment record ties a person to a specific instance of a thing, except here the enrolment record itself is central enough to be a genuine hub, not a thin join table.

Why does this matter enough to be the headline of the lesson? Because the alternative — attaching program-scoped facts directly to the Person Account — breaks the moment a patient is in more than one program, which in a real deployment is the common case, not the edge case. If a member's weight, engagement score, or assigned care team is a field on their Person Account, then being enrolled in both the wellness plan and the PT referral track means those two programs are silently sharing state. The wellness team sees PT engagement data they have no business seeing (and depending on the program, may not be authorized to see); the PT clinicians see gym check-in data that's irrelevant to discharge criteria. Worse, when the wellness enrolment ends but the PT enrolment continues, you don't have a clean way to say "this fact stopped being true when this program ended" if the fact was never scoped to the program in the first place.

So the design discipline is: **if a fact only makes sense in the context of one specific enrolment, it hangs off `CareProgramEnrollee` (or an object that itself hangs off the enrollee), not off the Person Account.** The Person Account stays the durable identity — name, demographics, contact info — that's true regardless of which programs the person happens to be in this year. Program-scoped state lives downstream of the enrollee record.

### The objects that hang off the enrollee

A handful of confirmed objects extend what a `CareProgramEnrollee` looks like in practice:

- **`CareProgramEnrollmentCard`** — a summarized, presentable view of the enrollment, the kind of thing a care coordinator glances at to get the current status of a participant without opening every related record.
- **`CareProgramEnrolleeProduct`** — links an enrollee to the specific `CareProgramProduct`(s) they're receiving. A program might offer several products (a device, a service tier, an educational module), and an individual enrollee's product assignment is enrollee-scoped, not program-wide.
- **`CareProgramGoal`** — the goals set for this participant, in this program (lose weight, complete X sessions, hit an A1C target). Goals are a natural candidate for looking like they belong to the patient generally, but they don't — the smoking-cessation program's goals and the PT program's goals are different objects with different owners and different completion criteria, even for the same person.
- **`CareProgramTeamMember`** — who is actively serving this particular enrollee in this particular program. A patient's PT team and their wellness-coaching team are different rosters, assigned independently.

Two more objects sit at the program level rather than the enrollee level, because they describe the program's rules rather than any one participant's state:

- **`CareProgramProvider`** — providers associated with delivering the program (a clinic, a specific practitioner network) — this is about who *can* deliver the program, distinct from `CareProgramTeamMember`, which is about who is *actually assigned* to a given enrollee.
- **`CareProgramEligibilityRule`**, paired with **`EnrollmentEligibilityCriteria`** — the rules that determine whether a candidate qualifies for the program at all, evaluated before or during the enrolment attempt. This is screening logic: age range, diagnosis code, insurance status, employer group — whatever the program requires — expressed as data the system can evaluate rather than a coordinator's private judgment call.

### The CRM seam: where this model reaches into familiar objects

This is the part of Health Cloud that will feel most immediately legible if you've built on core Salesforce before. Care Program Management doesn't invent a parallel universe of objects for everything adjacent to enrolment — it reaches into the standard CRM objects you already know:

- **Account / Person Account** — the enrollee's durable identity, as established in L02. The enrolment points back to this, but doesn't store program-scoped facts on it.
- **Lead** — a program candidate before they're a known patient or member can be sourced as a Lead, the same way a sales prospect is, before conversion.
- **Campaign** — outreach that drives candidates toward a program (a mailer, a community health fair, an employer benefits push) is a standard Campaign, connected to `CareProgram` via `CareProgramCampaign`.
- **Product** — the items or service tiers a program offers (`CareProgramProduct`) are modeled against the standard Product object, the same infrastructure Sales Cloud uses for a price book.
- **Survey Invitation** — screening questionnaires, satisfaction surveys, and outcome assessments sent to candidates or enrollees ride on the standard Survey/Survey Invitation infrastructure.
- **Service Appointment** — scheduled visits, coaching calls, or check-ins for an enrollee use the standard Field Service / Service Appointment object, not a program-specific scheduling object.
- **Task** — day-to-day follow-up work (call the candidate back, verify insurance, chase a missing form) is ordinary Task, assigned to a User.
- **User** — care team members who are internal staff are standard Users, same as any other Salesforce user.
- **Work Type** — used to characterize the kind of work a Service Appointment represents (an intake visit vs. a follow-up coaching session), same object Field Service uses elsewhere.

The takeaway: Care Program Management is less "a new subsystem" and more "a small number of new junction and rule objects (`CareProgramEnrollee`, `CareProgramEligibilityRule`, `CareProgramTeamMember`, and friends) wired into the CRM objects that already do sourcing, scheduling, and task management." If you already know how Leads convert, how Campaigns attribute, and how Service Appointments schedule, most of the mechanical work here is recognizing where those pieces get invoked, not learning a new paradigm.

### Two things this lesson will not tell you, on purpose

The exact lookup field on `CareProgramEnrollee` that points at the Person Account was not confirmed in the research behind this guide — the dev-guide excerpt describing the object didn't state whether it's a generically-named `AccountId` or a specifically-named patient field. Verify this against your own org's schema before writing code or SOQL against it; don't assume a field name from this lesson.

Separately, this lesson deliberately does not enumerate the Integrated Care Management object inventory (things like a care-plan-template object, goal/intervention/barrier objects at the broader care-plan level, distinct from `CareProgramGoal`). That object family sits adjacent to Care Program Management, addresses a related but distinct problem (the general clinical care plan, as opposed to a specific program's enrolment), and its object list wasn't confirmed here. If your work touches that area, look it up directly rather than assuming it mirrors the objects in this lesson.

## The workflow (copy this)

Use this sequence when you're standing up or reasoning about a new care program in Health Cloud.

1. **Define the `CareProgram` first, as a catalog entry, not a workflow.** Name it, describe what it offers, and — if the program follows a standard structured path — attach a `CareProgramPlanTemplate`. Resist the urge to think about individual participants yet; this step is entirely about what the program *is*.

2. **Define eligibility before you define enrolment.** Write out the `CareProgramEligibilityRule`(s) and the `EnrollmentEligibilityCriteria` that back them: what makes someone a candidate versus not. Do this as an explicit, reviewable list — age bands, diagnosis codes, employer group, insurance status, whatever the real program requires — before any candidate touches the system. Screening logic written after candidates start arriving tends to get bent to fit whoever showed up first.

3. **Decide how candidates are sourced, and model that as Lead/Campaign, not as a half-enrolled `CareProgramEnrollee`.** If outreach happens through a mailer or a health-fair booth, that's a Campaign. If a person responds and isn't yet a known patient, they're a Lead. Don't create an enrollee record for someone who hasn't cleared eligibility — that conflates "we're talking to this person" with "this person is in the program," and it will corrupt your enrolment metrics later.

4. **Run eligibility evaluation and convert the qualifying candidate into a `CareProgramEnrollee`.** This is the moment the CRM sourcing pattern (Lead/Campaign) hands off to the clinical/program pattern (enrollee). Everything from here forward is program-scoped and hangs off this enrollee record.

5. **Assign the care team via `CareProgramTeamMember`, scoped to this enrollee.** Don't reuse a team assignment from a different program the same patient happens to be in. Each enrolment gets its own roster, even when some humans overlap across rosters.

6. **Attach products via `CareProgramEnrolleeProduct`, and set goals via `CareProgramGoal`, both scoped to the enrollee.** These are the facts that describe what this specific participation looks like — never write them back to the Person Account.

7. **Use `CareProgramEnrollmentCard` as the at-a-glance view**, and standard objects (Service Appointment, Task, Work Type) for the operational cadence — scheduling visits, tracking follow-up work.

8. **When the program ends for this person — graduation, withdrawal, disenrollment — close out the enrollee record, not the patient.** The Person Account persists. Only this specific enrolment closes. If the same person re-enrolls later, or enrolls in a different program, that's a new `CareProgramEnrollee`, cleanly separated from the one that just closed.

## Produce the artifact

Model a 12-week diabetes-management program end to end, using the workflow above, and check every fact you'd store against the rule: does this belong to the program-in-general, or to this-person's-participation?

**Step 1 — the offering.** `CareProgram`: "12-Week Diabetes Management Program." Attach a `CareProgramPlanTemplate` describing the standard three-phase structure (education, monitoring, maintenance) every enrollee follows. This is one record, regardless of how many people eventually join.

**Step 2 — eligibility.** `CareProgramEligibilityRule` for this program says, roughly: active Type 2 diabetes diagnosis on file, enrolled in a qualifying insurance plan, age 18+. `EnrollmentEligibilityCriteria` expresses the specific checkable conditions. Write this down before candidate #1 shows up.

**Step 3 — sourcing.** The health plan runs a `Campaign` — a mailer to members with a recent diabetes-related claim. Members who respond and aren't yet in the CRM come in as `Lead` records. One responder, Maria, already exists as a Person Account (she's a member of the health plan already), so she skips the Lead step and goes straight to candidacy against her existing Account.

**Step 4 — enrolment.** Maria's eligibility is evaluated against the program's `CareProgramEligibilityRule` — she has the diagnosis on file and qualifying insurance. A `CareProgramEnrollee` record is created for her, linked to the diabetes program and (by whatever field your org uses — verify locally) back to her Person Account.

**Step 5 — team.** Two `CareProgramTeamMember` records are created against Maria's enrollee: a diabetes educator and a care coordinator. Note this team is specific to this enrolment — if Maria also happened to be in a separate PT referral track, that track has its own team, assigned to its own enrollee record, and the two rosters don't need to share members or even know about each other.

**Step 6 — products and goals.** A `CareProgramEnrolleeProduct` record links Maria's enrollee to a continuous glucose monitor the program provides. A `CareProgramGoal` record is set: A1C below 7.0 within 12 weeks. Both of these are meaningless outside the context of this specific enrolment — the monitor assignment and the target only make sense as "what Maria is doing in the diabetes program," not as general facts about Maria.

**Step 7 — operational cadence.** Weekly check-ins are modeled as `Service Appointment` records, tagged with a `Work Type` of "Diabetes Coaching Check-in." Follow-up items ("call Maria, she missed Tuesday's check-in") are ordinary `Task` records assigned to her care coordinator `User`.

**Step 8 — close-out.** At week 12, Maria hits her A1C target. The `CareProgramGoal` is marked complete, the `CareProgramEnrollee` is closed out as a successful completion. Her Person Account is untouched by any of this — no field on it says "completed diabetes program" directly; that fact lives, correctly, on the closed enrollee record, queryable by walking from the Account to its enrollments.

Walking through this, notice that at no point did a program-specific fact — the eligibility basis, the team, the device, the A1C target, the check-in cadence — get written to the Person Account. Every one of them hangs off `CareProgramEnrollee` or an object one hop downstream of it. That's the discipline this lesson is teaching, applied.

## Pitfalls

**1. Storing program state on the Person Account "because it's easier to query."**
It's tempting to add a `Current_A1C_Target__c`-style field directly to the Account so a report doesn't need a join. This works fine until the patient is in two programs with two different targets, or the program changes and the old target needs to be historized. *Fix:* keep program-scoped facts on the enrollee (or downstream of it), and build reports that join through the enrollee. The extra join is cheap; untangling two programs' data that got merged onto one Account field is not.

**2. Treating `CareProgramEnrollee` as a status flag rather than a real record with its own team, goals, and products.**
Some builds under-use the object — creating it, setting a status, and hanging everything else off the patient anyway, as if the enrollee record were just a checkbox that says "yes, enrolled." *Fix:* if you find yourself reaching for the Account to store something that only applies during this enrolment, that's a signal the enrollee object (or a child of it) is where that data belongs.

**3. Confusing `CareProgramProvider` (who can deliver the program) with `CareProgramTeamMember` (who is actually assigned to this enrollee).**
These answer different questions — the provider network is a program-level fact; the team assignment is enrollee-level. Writing team-assignment logic against the provider list, or vice versa, produces a model that can't distinguish "this clinic is in-network for the program" from "this clinician is Maria's assigned coordinator."
*Fix:* keep the two questions separate in your data model and in whatever code evaluates them — program-level eligibility of a provider is not the same fact as an individual assignment.

**4. Creating an enrollee record before eligibility has actually been evaluated.**
It's convenient to create the `CareProgramEnrollee` the moment someone expresses interest, then walk it back if they don't qualify. This blurs "candidate" and "enrolled," and it pollutes your enrolment funnel metrics — every report on "how many people are enrolled" now has to filter out the ones who never actually qualified. *Fix:* keep candidates as Leads (or as evaluated-but-not-yet-enrolled Person Accounts) until eligibility clears, and only then create the enrollee.

**5. Assuming `CareProgramEnrollee` behaves like a single global "is this patient in our system" flag.**
Especially for teams coming from a simpler CRM background, it's natural to expect one enrolment record per patient, full stop. In practice a patient can and often does have several concurrent `CareProgramEnrollee` records, one per program. Code, reports, and sharing rules that assume "one enrollee per patient" will silently drop or merge data the moment a patient is in a second program. *Fix:* always design and query with the possibility of multiple concurrent enrollments in mind, even if your first program launch only has one.

**6. Guessing the Person Account lookup field name on `CareProgramEnrollee` instead of checking the org.**
Because this fact wasn't confirmed in the research behind this lesson, assuming it's called `AccountId`, `PatientId`, or anything else without checking is a good way to write SOQL that either fails or silently queries the wrong field. *Fix:* inspect the actual object schema (Setup → Object Manager, or a describe call) before writing code against it.

**7. Naming Integrated Care Management objects (a general care-plan-template, goal, intervention, or barrier object outside `CareProgramGoal`) as if they were part of this model.**
That object family is adjacent, not identical, and its inventory wasn't confirmed here. Treating it as interchangeable with Care Program Management's objects risks modeling the wrong thing — a general clinical care plan is not the same artifact as a specific program's enrolment plan.
*Fix:* if the work calls for general care planning outside a named program, research that object family separately rather than reusing this lesson's object list.

## Terms used

- **CareProgram**: The catalog-level offering — a defined set of activities (therapy, financial assistance, education, wellness/fitness) made available to a population by an employer or insurer. Exists independently of any individual participant.

- **CareProgramEnrollee**: The junction object representing one participant's enrolment in one program. The central hub for program-scoped facts about that participation — team, products, goals — as distinct from durable identity, which stays on the Person Account.

- **CareProgramEnrollmentCard**: A summarized, presentable view of an enrollment's current state, meant for quick review by a coordinator or clinician.

- **CareProgramProduct**: A product or service tier offered by a program (a device, a service level, an educational module), modeled against the standard Product object.

- **CareProgramEnrolleeProduct**: Links a specific enrollee to the specific product(s) they're receiving — enrollee-scoped, not program-wide.

- **CareProgramTeamMember**: A person (internal User, external provider, or otherwise) actively assigned to serve a specific enrollee within a specific program. Distinct from `CareProgramProvider`.

- **CareProgramProvider**: A provider associated with delivering a program at the program level — describes who *can* deliver the program, not who is assigned to a given enrollee.

- **CareProgramEligibilityRule** / **EnrollmentEligibilityCriteria**: The rule and its checkable criteria that determine whether a candidate qualifies for a program, evaluated before or during enrolment.

- **CareProgramGoal**: A goal set for a specific participant within a specific program (e.g., a target A1C, a session-completion count). Scoped to the enrollee, not the patient generally.

- **CareProgramCampaign**: The association between a `CareProgram` and a standard Salesforce Campaign driving outreach toward it.

- **CareProgramPlanTemplate**: A reusable structured plan (phases, checkpoints) that a program's enrollees follow, so enrolment doesn't start from a blank page each time.

- **Person Account**: As established in L02, the durable identity record for a patient — demographics and contact info that remain true regardless of which programs the person is currently enrolled in. Program-scoped facts do not belong here.

- **Lead**: The standard Salesforce object used to represent a program candidate who is not yet a known patient or member, prior to conversion.

## Going deeper

Before moving to L05, sit with two exercises.

First, take the diabetes-program walkthrough from this lesson and add a second, concurrent program for the same patient — say, a financial-assistance program tied to her employer. Write out, object by object, which records are new versus shared. You should end up with two separate `CareProgramEnrollee` records, two separate team rosters (possibly overlapping in personnel, but not in assignment records), and zero new fields on the Person Account. If you find yourself wanting to add anything to the Account to make this work, that's the pitfall from this lesson showing up in practice — resist it and find the enrollee-scoped home instead.

Second, sketch the enrolment lifecycle for a program you know something about — gym membership, a subscription box, a course platform, anything with a "some people are candidates, fewer become active, fewer still complete" shape. Map its stages onto the state diagram below. The shape recurs constantly outside healthcare because it's a general CRM pattern, not a clinical one; recognizing it will make the next Health Cloud object you encounter easier to place.

The next lesson, L05, picks up where this one lets go: once a patient has one or more active enrollments, team assignments, and goals, how does a clinician or coordinator actually *see* all of it in one place? That's the Patient Card and the Enhanced Health Timeline — both of which are configured views assembled from the objects you've now met, not new data you need to populate. What you modeled here is exactly the material that view will be built on top of.

---

```mermaid
erDiagram
    CareProgram ||--o{ CareProgramEnrollee : "has enrolled participants via"
    CareProgram ||--o{ CareProgramEligibilityRule : "screens candidates via"
    CareProgram ||--o{ CareProgramProvider : "is delivered by"
    CareProgram ||--o{ CareProgramCampaign : "is promoted by"
    CareProgram ||--o| CareProgramPlanTemplate : "structures enrollees via"
    CareProgramEligibilityRule ||--o{ EnrollmentEligibilityCriteria : "is defined by"
    CareProgramEnrollee }o--|| "Account (Person Account)" : "belongs to"
    CareProgramEnrollee ||--o{ CareProgramTeamMember : "is served by"
    CareProgramEnrollee ||--o{ CareProgramEnrolleeProduct : "receives"
    CareProgramEnrollee ||--o{ CareProgramGoal : "targets"
    CareProgramEnrollee ||--o| CareProgramEnrollmentCard : "is summarized by"
    CareProgramEnrolleeProduct }o--|| CareProgramProduct : "instance of"
    CareProgramTeamMember }o--|| User : "may be a"
```

```mermaid
stateDiagram-v2
    [*] --> Candidate: sourced via Lead or Campaign
    Candidate --> Screened: eligibility evaluation runs
    Screened --> Ineligible: fails CareProgramEligibilityRule
    Screened --> Enrolled: passes eligibility criteria
    Ineligible --> [*]
    Enrolled --> Active: team assigned, plan started
    Active --> Active: goals tracked, appointments occur
    Active --> Completed: goals met, program finished
    Active --> Withdrawn: participant or program exits early
    Completed --> [*]
    Withdrawn --> [*]
```

```mermaid
flowchart LR
    A["Lead<br/>(sourced candidate)"] --> B["Campaign<br/>(outreach driving interest)"]
    B --> C{"Eligibility evaluation<br/>CareProgramEligibilityRule"}
    C -->|"fails criteria"| D["Remains Lead / Candidate<br/>no enrollee created"]
    C -->|"passes criteria"| E["CareProgramEnrollee created"]
    E --> F["CareProgramTeamMember assigned"]
    E --> G["CareProgramEnrolleeProduct attached"]
    E --> H["CareProgramGoal set"]
```
