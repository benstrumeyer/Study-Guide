# L02 — Factories, Builders, and a Shared Test-Data Toolkit

## Intuition

Picture a film set with forty different scenes, each needing "a car." If every scene's crew builds its own car from scratch — different paint, different engine, half of them missing a steering wheel — you get continuity errors and wasted labor. The professional answer is a props department: one team owns a small fleet of cars, keeps them in working order, and hands out the right one (or lets a scene customize the color) on request.

Test data has the same failure mode. Open ten test files in a mature codebase and you'll usually find ten different hand-rolled versions of "a user," each missing a field the others have, each drifting further from what `User` actually looks like in production. Nobody owns this shape. When the schema changes, nobody knows which of the ten copies still lies.

This lesson is about graduating test data through a maturity ladder — inline literals, then fixtures, then factories, then builders — and knowing the specific moment a piece of construction logic stops being "this test's business" and becomes "this codebase's business," at which point it moves into a shared, owned, versioned package that every test file imports instead of reinvents. The artifact is that package: a real props department, not forty ad-hoc cars.

## What's actually happening

Three words get used interchangeably in casual conversation — fixture, factory, builder — but they are different tools solving different problems, and conflating them is where most test-data pain starts.

**Fixture**: a static, pre-built chunk of data (a JSON file, a constant object, a seeded database row) that gets loaded or referenced as-is. No parameters, no variation. Good for "the one specific weird case," bad as a general-purpose object generator because every consumer either uses it verbatim or starts mutating it in place (which creates shared-mutable-state bugs — see L03).

**Factory**: a function that *constructs* a valid instance of a domain object, filled with sensible, non-arbitrary defaults, and accepts overrides for the fields the test actually cares about. A factory answers "give me *a* user" — the test only names what's different about *this* user.

**Builder**: a stateful, usually fluent/chainable API for constructing an object incrementally, especially when the object has many optional parts, nested associations, or a natural step-wise assembly (a subscription with a plan, trial period, add-ons, and seats; an order with line items and a shipping method). A builder answers "walk me through assembling this specific, complicated thing."

The distinguishing question is not "which pattern is fancier" — it's **cardinality and shape of variation**. A flat object with a handful of independent fields wants a factory. A deeply nested object with conditional/ordered construction wants a builder. A single frozen edge case wants a fixture.

```
inline literal → local fixture → local factory → shared/owned factory or builder
   (1 test)        (1 file)        (1 file)          (whole codebase)
```

Each step right is a *promotion*, not a rewrite — the constructor function usually looks the same, its address in the repo and its ownership model change.

**Valid-by-default construction** is the property that makes factories worth having at all. `createUser()` with zero arguments must produce an object that satisfies every constraint the real system enforces: required fields populated, foreign keys pointing at things that exist, invariants (start date before end date, non-negative balance) already true. If a factory needs eight required overrides just to not throw a validation error, it has failed at its one job — it has pushed the burden of understanding the whole schema back onto every test author, which is exactly the problem factories exist to remove. The test should only specify the one or two fields relevant to *what it's testing*; everything else should be noise-free boilerplate the factory absorbs.

This connects directly to signal-to-noise in test reading (see `writing-good-tests`): `createOrder({ status: 'refunded' })` tells a reader "this test is about refunded orders" in one line. A hand-built sixteen-field object literal tells the reader nothing except that the author copy-pasted from another test.

The tension underneath all of this: factories often want *realistic-looking* random data (via something like Faker) so tests don't accidentally pass because every test uses `email: 'a@a.com'` and collides, but *uncontrolled* randomness breaks reproducibility — a flaky test that only fails on unlucky random input is a debugging nightmare. The resolution used in the artifact below is a **sequence counter** for uniqueness (deterministic, monotonic) plus **seeded** randomness for realism, so a failure is always reproducible from the seed. Determinism at scale is covered fully in L06; here it only needs to be *locally* deterministic enough that a shared factory doesn't introduce flakiness into every test that touches it.

## The workflow

**1. Audit before you build anything.** Grep the repo for the constructors you're tempted to centralize:

```
rg "id: 'u_|id: \"u_" --type ts   # ad-hoc user literals
rg "new Order\(|createOrderRow\(" --type ts
```

Count occurrences per file and per package. You are looking for the objects with the highest *duplication × churn* — objects that get rebuilt everywhere AND whose shape changes often enough that every copy is a future migration.

**2. Apply promotion criteria — don't centralize on vibes.**

| Signal | Threshold | Verdict |
|---|---|---|
| Used identically in ≥3 files within one package | Local factory → keep local, but stop copy-pasting | Promote to package-local `factories/` folder |
| Used across ≥2 packages/services in the monorepo | Cross-package duplication | Promote to shared package |
| Object's schema changed and broke tests in >1 file last time it changed | Multi-site blast radius | Promote to shared package |
| Domain object is core to the product (appears in almost every feature's tests) | High leverage | Promote to shared package, prioritize builder if nested |
| Used once, in one test, unlikely to recur | No leverage | Leave as inline literal or local fixture — do NOT promote |

That last row matters as much as the others: premature promotion of a single-use helper creates a dependency every other team now has to learn, version, and review changes to, for a payoff that never arrives. Promotion is a cost (ownership, versioning, discovery overhead) traded for a benefit (no drift, no duplication) — only pay it where the audit shows real duplication or real churn.

**3. Design the factory API.** Defaults come from what "the happy path" looks like in the domain, not from what's convenient to type. Provide **traits** — named variants of common non-default states — instead of asking every call site to remember which five overrides make "an expired trial user."

**4. Design the builder API** only for objects where step order or optional composition actually matters. If a factory-with-overrides can express every state a test needs in one function call, you don't need a builder — don't add ceremony the object doesn't require.

**5. Package it as a real dependency**, not a folder that happens to be importable. Give it a name, a `package.json`, a place in the workspace, and mark it `private`/test-only so it can never leak into production bundles.

**6. Write the README that assigns ownership.** A shared module without a named owner rots into a dumping ground — every team adds "just one more trait" and nobody ever deletes anything. The README needs: who owns it, how to propose a change, what the deprecation policy is for renaming or removing a factory, and how factory shape gets kept in sync with the real schema.

**7. Enforce the sync contract.** The single most common failure of shared test-data packages is *drift*: production changes the shape of `User`, the factory doesn't get updated, and now every test using `createUser()` is testing against a lie the system no longer implements. Tie the factory's return type to the same type the application code uses (`import type { User } from '@acme/domain'`) so a schema change becomes a compile error in the factory, not a silent gap.

**8. Migrate incrementally**, highest-duplication object first, leaving the older inline call sites for a follow-up sweep — don't block the shared package's usefulness on a big-bang rewrite of every existing test.

## Produce the artifact

The artifact for this lesson is a real shared, owned test-data package. Below is the shape it takes in a TypeScript codebase (an e-commerce/SaaS example — the same structure works in any stack; only the syntax changes). The five most-constructed domain objects here are `User`, `Organization`, `Product`, `Order`, and `Subscription`.

```
packages/test-data/
├── README.md
├── package.json
└── src/
    ├── index.ts
    ├── sequence.ts
    ├── factories/
    │   ├── user.factory.ts
    │   ├── organization.factory.ts
    │   ├── product.factory.ts
    │   └── order.factory.ts
    └── builders/
        └── subscription.builder.ts
```

`src/sequence.ts` — deterministic uniqueness without global test order dependence:

```ts
let counters: Record<string, number> = {};

export function nextSeq(key: string): number {
  counters[key] = (counters[key] ?? 0) + 1;
  return counters[key];
}

// Call once between test files/suites (e.g. in a Vitest/Jest setup hook)
// so runs are reproducible but don't collide across parallel workers.
export function resetSequences(): void {
  counters = {};
}
```

`src/factories/user.factory.ts` — valid-by-default, with overrides and named traits:

```ts
import { faker } from '@faker-js/faker';
import type { User } from '@acme/domain';
import { nextSeq } from '../sequence';

faker.seed(20260701); // fixed seed: realistic but reproducible

function base(overrides: Partial<User> = {}): User {
  const n = nextSeq('user');
  return {
    id: `usr_${n}`,
    email: `user${n}@example.test`,
    name: faker.person.fullName(),
    role: 'member',
    status: 'active',
    organizationId: overrides.organizationId ?? `org_${n}`,
    createdAt: new Date('2026-01-01T00:00:00Z'),
    ...overrides,
  };
}

export const createUser = Object.assign(base, {
  admin: (overrides: Partial<User> = {}) =>
    base({ role: 'admin', ...overrides }),
  suspended: (overrides: Partial<User> = {}) =>
    base({ status: 'suspended', ...overrides }),
});
```

`src/builders/subscription.builder.ts` — used where composition/order genuinely matters:

```ts
import type { Subscription, Plan, User } from '@acme/domain';
import { nextSeq } from '../sequence';

export class SubscriptionBuilder {
  private plan: Plan = 'starter';
  private trialDays = 0;
  private seats: User[] = [];

  withPlan(plan: Plan): this {
    this.plan = plan;
    return this;
  }

  withTrial(days: number): this {
    this.trialDays = days;
    return this;
  }

  addSeat(user: User): this {
    this.seats.push(user);
    return this;
  }

  build(): Subscription {
    const n = nextSeq('subscription');
    return {
      id: `sub_${n}`,
      plan: this.plan,
      status: this.trialDays > 0 ? 'trialing' : 'active',
      trialEndsAt:
        this.trialDays > 0
          ? new Date(Date.now() + this.trialDays * 86_400_000)
          : null,
      seatUserIds: this.seats.map((u) => u.id),
    };
  }
}
```

Usage from any test in the codebase — note how little each call site has to say:

```ts
import { createUser } from '@acme/test-data';
import { SubscriptionBuilder } from '@acme/test-data';

test('suspended admins cannot check out', () => {
  const admin = createUser.admin({ status: 'suspended' });
  const sub = new SubscriptionBuilder()
    .withPlan('pro')
    .withTrial(14)
    .addSeat(admin)
    .build();

  expect(canCheckout(admin, sub)).toBe(false);
});
```

`README.md` — the ownership contract that keeps this from decaying:

```markdown
# @acme/test-data

Shared, owned test-data factories and builders for User, Organization,
Product, Order, and Subscription. Import this instead of hand-building
these objects in test files.

**Owner:** Platform team (@platform-team) — CODEOWNERS enforced on `src/`.

**Update policy**
- New factory or trait: open a PR, one approval from @platform-team.
- Breaking change (removed field, renamed export, changed default that
  flips existing test outcomes): requires a migration note in this
  README's Changelog section and a ping in #test-infra before merge.
- Deprecated exports stay for one release cycle with a `@deprecated`
  JSDoc tag before removal.

**Promotion criteria** (when to add something here vs. keep it local)
- Used identically in 3+ files, or 2+ packages → promote.
- Broke tests in multiple files the last time its schema changed → promote.
- Single-use, unlikely to recur → do not promote; keep it inline.

**Schema drift guarantee**
Every factory return type is `import type { X } from '@acme/domain'`.
If the domain type changes shape, `tsc` fails here before it fails in
consuming test suites — that's the early-warning signal this package
exists to provide.

**Changelog**
- 2026-06-02: `createOrder` default status changed from `pending` to
  `draft` to match the new checkout flow. Ran a codemod across 340
  call sites; no manual action needed for callers using overrides.
```

That README, plus the five factories/builder and their sync-to-schema guarantee, is the artifact: a props department with a name on the door and a policy taped to it.

## Pitfalls

- **Factories that aren't actually valid by default.** If `createOrder()` throws unless you pass six required fields, you've built a slightly-shorter object literal, not a factory. The whole point is that zero-argument calls succeed.
- **The God fixture.** A single giant `fixtures.json` (or `testData.ts` module) that every test imports and mutates in place. Mutations leak across tests that happen to run in the same process — this is the seed of the hermeticity violations covered in L03.
- **Silent drift from production shape.** The factory was written once, the real schema gained a required field, nobody updated the factory, and now every test is exercising a shape production can no longer produce. Guard with shared types (shown above) or a runtime schema check (e.g., validate factory output against the same Zod schema production uses) that fails loudly in CI, not a passive hope someone notices.
- **Overrides that produce invalid states nobody meant to test.** `createUser({ organizationId: undefined })` should fail fast (type error or runtime assertion) rather than silently building a user with no organization that later causes a confusing failure three layers downstream.
- **No owner, so no pruning.** A shared package with no CODEOWNERS entry accretes traits forever — `createUser.adminButAlsoSuspendedAndOnTrial()` — because adding is easy and nobody has the standing to say no or delete stale ones.
- **Randomness without a fixed seed.** A factory that calls `faker.x()` without seeding produces a different object every run. When a test fails only sometimes, "was it the code or was it this run's random data" becomes an expensive question. Seed it, and reset sequences between suites.
- **Builder ceremony for flat objects.** Reaching for `.withX().withY().build()` on an object with three independent optional fields is more code to read than `createThing({ x, y })`. Match the tool to the actual shape of the variation, not habit.
- **Duplicated validation logic.** If the factory re-implements "end date must be after start date" instead of importing the same validator/schema the application uses, the two copies will eventually disagree, and the factory will start generating objects the real system would reject.
- **Premature promotion.** Moving a single test file's one-off helper into the shared package "just in case" adds a dependency, a review burden, and a discovery cost (now there are 40 exports to scroll through) for zero present benefit. Promote on evidence (the audit + criteria table), not anticipation.
- **Breaking renames with no deprecation window.** Renaming `createOrder` to `buildOrder` in one PR breaks every consuming test suite simultaneously across a monorepo. Deprecate first, remove later, exactly as the README's update policy states.

## Terms used

- **Fixture** — static, pre-built test data used as-is; no parameters or generation logic.
- **Factory** — a function that constructs a valid domain object with sensible defaults, accepting overrides for the fields under test.
- **Builder** — a stateful, incremental (often fluent/chainable) API for assembling a complex object step by step, useful when construction order or optional composition matters.
- **Object Mother** — the classic name (Growing Object-Oriented Software, Guided by Tests) for a centralized factory of pre-configured test objects; factories/builders here are the modern, parameterized descendant of that pattern.
- **Valid-by-default construction** — the property that a factory's zero-argument output already satisfies every schema constraint and invariant the real system enforces.
- **Trait** — a named, pre-configured variant of a factory's default (e.g., `.admin()`, `.suspended()`) that encodes a common non-default state so call sites don't repeat the same overrides everywhere.
- **Sequence/counter** — a monotonically increasing generator used to guarantee uniqueness (IDs, emails) deterministically, without relying on true randomness.
- **Promotion criteria** — the explicit thresholds (duplication count, cross-package usage, churn history) that decide when local test-data logic should move into a shared, owned package.
- **Schema drift** — the state where a factory's output shape no longer matches what the real application constructs or validates, because one changed and the other didn't.
- **CODEOWNERS** — a repo mechanism (GitHub/GitLab) that requires review from a designated owner/team before merging changes to specific paths; used here to keep the shared package from becoming ownerless.

## Going deeper

- Previous: [[./L01-test-data-as-a-controlled-variable.md]] — why test data is a variable to control at all, and the data-caused vs. code-caused failure distinction this lesson's factories exist to eliminate.
- Next: [[./L03-hermetic-tests-isolation-contract.md]] — once you have shared factories, the next failure mode is shared *mutable state* between tests; the isolation contract covers why fixtures must be freshly constructed, never reused by reference.
- [[./L06-synthetic-data-at-scale.md]] — this lesson's single-row, deterministic factories are the building block; L06 covers generating thousands of rows with distribution fidelity and referential integrity.
- [[./L07-pii-safe-synthetic-data.md]] — when factory defaults need to mimic real user data (names, emails, addresses) without ever touching real PII.
- [[./L10-test-data-as-organizational-platform.md]] — this lesson's one owned package is the seed of L10's org-wide test-data platform, where multiple shared packages, self-service tooling, and governance standards operate across many teams.
- `writing-good-tests` (existing corpus) — the signal-to-noise argument for why `createOrder({ status: 'refunded' })` is a better test line than a sixteen-field literal.
- `tdd` (existing corpus) — factories and builders are what make red-green-refactor cycles fast to write without re-deriving valid object shapes every time.
- `data-modeling` (existing corpus) — the domain types your factories must stay in sync with; schema drift is a data-modeling problem wearing a testing costume.
- `design-docs-adrs` (existing corpus) — treat the decision to promote an object's construction logic to a shared package as a small ADR: what triggered it, what alternative (stay local) was rejected, and why.
