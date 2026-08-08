# L04 — Putting the Domain in the Center — Hexagonal, Clean, and Onion

> **The inside should not know the outside exists**: flip your dependencies so the domain owns its contracts, and every framework, database, and HTTP handler becomes a replaceable plug-in.

**Tier:** Novice  ·  **Lesson handle:** Take the layered design from Rung 2 and invert the data-access dependency: define a repository port owned by the domain, push the database into an adapter that implements it, and show that the domain no longer imports the ORM and can be tested in memory.

---

## Intuition

Picture a portable generator — the kind you bring camping. The generator produces electricity. It does not care whether you plug in a lamp, a phone charger, or a coffee maker. It exposes a standard socket (the port), and anything that fits the plug shape (the adapter) can draw from it. The generator's internals — the engine, the alternator, the fuel tank — have no knowledge of what is plugged in. If the lamp breaks you swap it out. If you want to move from propane to gasoline you replace the engine, but the sockets on the outside stay exactly the same.

Now flip the mental model inward. Your business logic is the generator — the thing that matters, the thing that produces value. HTTP handlers, SQL databases, message queues, email services, and third-party APIs are the appliances. In a naive layered architecture you wire those appliances directly into the generator's guts. The generator's alternator has a USB cable hard-soldered to a specific phone. It can never charge a different phone. You can never test the alternator without that specific phone present.

Hexagonal Architecture (also called Ports and Adapters), Clean Architecture, and Onion Architecture are three names for one central insight: **the domain core should own the contract, not depend on it**. The domain defines what shape a plug must have (the port). Infrastructure code is the plug (the adapter). If you want to swap Postgres for SQLite, or swap a real email service for a fake one in tests, you swap the adapter. The domain never changes.

This is the Dependency Inversion Principle in its most architectural expression. Instead of high-level policy depending on low-level detail, you flip it: both depend on an abstraction, and the abstraction is owned by the high-level module — the domain.

---

## What's Actually Happening

### The Problem With Naive Layering

In Rung 2 you learned about the classic three-layer stack: Presentation → Business Logic → Data Access. The layers create some order, but there is a hidden assumption baked in: each layer imports and depends on the layer below it. Business logic imports the ORM. The ORM knows about your database schema. If you want to run a unit test on a piece of business logic, the ORM tries to open a database connection. The test either needs a real database or a complex mock of the ORM. The dependency arrow runs downward, and the database is at the bottom of the arrow — meaning everything above it is implicitly coupled to it.

Here is what that coupling looks like in code:

```python
# business_logic.py — a naive layered design
from orm import Session, UserModel   # <-- domain imports infrastructure

def get_user_display_name(user_id: int) -> str:
    session = Session()
    user = session.query(UserModel).filter_by(id=user_id).first()
    return f"{user.first_name} {user.last_name}"
```

To test `get_user_display_name` you need a database. The domain has leaked its own identity down into the data layer.

### Ports: The Domain's Vocabulary for the Outside World

A **port** is an interface — a description of what the domain needs, expressed in the domain's own language. The domain does not say "I need a SQLAlchemy session." It says "I need something that can find a User by ID and save a User." That description is written in terms the domain already understands: the `User` entity from your domain model.

```python
# domain/ports.py — owned by the domain
from abc import ABC, abstractmethod
from domain.entities import User

class UserRepository(ABC):
    @abstractmethod
    def find_by_id(self, user_id: int) -> User | None:
        ...

    @abstractmethod
    def save(self, user: User) -> None:
        ...
```

This file lives inside your domain package. It has no imports from SQLAlchemy, no imports from Django, no imports from anything external. It is pure Python (or pure Go, or pure TypeScript — whatever your language is). It describes a contract in the domain's own terms.

### Adapters: The Outside World Speaking the Domain's Language

An **adapter** is a concrete class that implements the port. It lives in an infrastructure layer and it is allowed to import external frameworks because that is literally its job.

```python
# infrastructure/postgres_user_repository.py
from domain.ports import UserRepository
from domain.entities import User
from sqlalchemy.orm import Session
from infrastructure.models import UserModel

class PostgresUserRepository(UserRepository):
    def __init__(self, session: Session):
        self._session = session

    def find_by_id(self, user_id: int) -> User | None:
        row = self._session.query(UserModel).filter_by(id=user_id).first()
        if row is None:
            return None
        return User(id=row.id, first_name=row.first_name, last_name=row.last_name)

    def save(self, user: User) -> None:
        row = UserModel(id=user.id, first_name=user.first_name, last_name=user.last_name)
        self._session.merge(row)
        self._session.commit()
```

Notice the direction of imports. The adapter imports `UserRepository` from the domain (the domain owns the contract). The domain never imports the adapter. The arrow has been flipped.

### The Domain Core Is Now Free

With the port defined, the business logic can be rewritten to depend only on the abstraction:

```python
# domain/use_cases.py
from domain.ports import UserRepository

def get_user_display_name(user_id: int, repo: UserRepository) -> str:
    user = repo.find_by_id(user_id)
    if user is None:
        raise ValueError(f"No user with id {user_id}")
    return f"{user.first_name} {user.last_name}"
```

The use case does not know what `repo` is at runtime. It could be Postgres. It could be MySQL. It could be an in-memory dictionary. The domain does not care, and — crucially — the domain does not import anything that would prevent you from running it in isolation.

Testing without any infrastructure is now trivial:

```python
# tests/test_use_cases.py
from domain.use_cases import get_user_display_name
from domain.entities import User
from domain.ports import UserRepository

class InMemoryUserRepository(UserRepository):
    def __init__(self, users: list[User]):
        self._store = {u.id: u for u in users}

    def find_by_id(self, user_id: int) -> User | None:
        return self._store.get(user_id)

    def save(self, user: User) -> None:
        self._store[user.id] = user

def test_display_name_concatenates_names():
    repo = InMemoryUserRepository([User(id=1, first_name="Ada", last_name="Lovelace")])
    result = get_user_display_name(1, repo)
    assert result == "Ada Lovelace"
```

No database. No network. No configuration files. The test runs in milliseconds.

### Driving vs. Driven Adapters

Alistair Cockburn, who named the Hexagonal pattern in the early 2000s, made a useful distinction between the two sides of the hexagon.

**Driving adapters** (also called primary adapters) are the things that call into your application. An HTTP controller, a CLI handler, a message queue consumer, a gRPC server endpoint — these are all driving adapters. They translate an external signal (an HTTP request, a command-line argument, a queue message) into a call to a use case or domain service. They initiate the conversation.

**Driven adapters** (also called secondary adapters) are the things your application calls out to. A Postgres repository, a Redis cache, an email sender, an S3 file store, a payment gateway client — these are all driven adapters. Your application initiates the call, and the adapter fulfills it.

Every driven adapter implements a port owned by the domain. Every driving adapter depends on a use case or application service owned by the domain (not the other way around — the domain has no idea what HTTP is).

The hexagon in the name is not meant to be taken literally — it just conveys the idea that there are multiple sides through which external things can interact with the core. You could draw it as a circle with any number of entry and exit points.

```mermaid
flowchart LR
    HTTP["HTTP Controller<br/>(driving adapter)"] --> UC["get_user_display_name<br/>(use case)"]
    UC --> PORT["UserRepository<br/>(port, owned by domain)"]
    PG["PostgresUserRepository<br/>(driven adapter)"] -.implements.-> PORT
    UC -.injected at runtime.-> PG
```

*Import arrows point only toward the domain; the concrete adapter is handed in, never imported.*

### Three Names, One Idea

You will encounter three architecture names that all express the same core insight with slightly different visual metaphors.

**Hexagonal Architecture (Ports and Adapters)** — Alistair Cockburn, 2005. The domain is a hexagon. Ports are the faces of the hexagon. Adapters plug into the faces from outside. The key distinction is driving vs. driven sides.

**Onion Architecture** — Jeffrey Palermo, 2008. The domain is the center of a set of concentric rings. Moving outward: Domain Model → Domain Services → Application Services → Infrastructure/UI. Each ring can only depend on rings closer to the center. The domain model in the very center has no outward dependencies at all.

**Clean Architecture** — Robert C. Martin (Uncle Bob), 2012. The center is Entities (enterprise business rules). Surrounding it: Use Cases (application business rules). Then: Interface Adapters (controllers, presenters, gateways). Outermost: Frameworks and Drivers (DB, web, UI). The Dependency Rule states that source-code dependencies can only point inward. Nothing in an inner ring knows anything about an outer ring.

All three say the same thing in different pictures: the domain is the center, dependencies point inward, and the inner rings know nothing about the outer rings. You can mix vocabulary from all three — most practitioners do.

### The Dependency Rule

The Dependency Rule is the single sentence that explains everything: **source-code dependencies must always point toward the center**.

This is not about the direction data flows at runtime — data flows in both directions. It is about which module `import`s which. An HTTP controller may call a use case. At runtime, data flows from the HTTP layer inward to the use case. But in source code, the use case does not import the HTTP controller. The HTTP controller imports the use case interface. The arrow in source code points inward, even though the data flow goes both ways.

When people violate this rule, they usually do it in one of two ways. Either they import a framework class directly into a domain entity (the domain knows about Spring, or Django, or SQLAlchemy), or they import an infrastructure class directly into a use case (the use case knows about Postgres specifically, not just "a repository"). Both corruptions make the domain untestable without starting the whole stack.

### The Role of Dependency Injection

The domain defines the port (an interface). The infrastructure implements the adapter. But something has to hand the adapter to the use case at runtime. That something is a **dependency injection container** or, in simpler setups, a **composition root** — a single place at the edge of the system (usually the startup code) where you wire the concrete adapters to the abstract ports and pass them in.

```python
# main.py — the composition root
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from infrastructure.postgres_user_repository import PostgresUserRepository
from domain.use_cases import get_user_display_name

engine = create_engine("postgresql://...")
Session = sessionmaker(bind=engine)
session = Session()

repo = PostgresUserRepository(session)
# Now inject repo wherever the use case is called
```

The composition root is the one place that is allowed to know about everything — it is the wiring diagram. Everything else only knows about its immediate neighbors.

### What Lives Where

| Layer | What goes here | What it may import |
|---|---|---|
| Domain Entities | Pure data and business invariants | Nothing external |
| Domain Ports | Interfaces describing what the domain needs | Domain entities only |
| Use Cases / Application Services | Orchestration of domain logic | Domain entities, domain ports |
| Interface Adapters (driving) | HTTP controllers, CLI, gRPC handlers | Use cases, application services |
| Interface Adapters (driven) | Repository implementations, external API clients | Domain ports (to implement), ORM, HTTP clients |
| Composition Root | Wires everything together | Everything |

---

## The Workflow (copy this)

This is the procedure for inverting a single dependency in an existing layered application. Run it once for data access; then apply it to every other external dependency.

**1. Identify the coupling.**
Find a use-case or service class that directly imports an ORM model, a database session, an HTTP client, or any other infrastructure class. Write it down.

**2. Describe what the domain actually needs.**
Ignore the implementation entirely. Ask: "What operations does my domain need to perform, expressed in domain terms?" For a user repository this might be: find a user by ID, find all users with a given role, persist a user. Write those as method signatures using domain types only.

**3. Define the port.**
Create an abstract base class (Python), an interface (TypeScript/Java/Go), or whatever your language uses for contracts. Place it inside your domain package — not in an infrastructure package. The domain owns this file.

**4. Rewrite the use case to depend on the port.**
Change the import in your use case from the concrete ORM class to the abstract port. Inject the port as a constructor argument or function parameter rather than creating it inside the use case.

**5. Create the concrete adapter.**
In your infrastructure package, create a class that implements the port. This class may freely import the ORM, database drivers, or any external library. Map between infrastructure types (ORM rows) and domain types (domain entities) inside this class.

**6. Move the mapping logic into the adapter.**
If your use case was doing any ORM-specific transformation (converting a `UserModel` row into a `User` entity), pull that into the adapter. The use case should never see a `UserModel`.

**7. Create the in-memory adapter.**
Write a second implementation of the port using an in-memory data structure (a dictionary, a list). This is your test double. It should take no constructor arguments beyond the initial data.

**8. Update the composition root.**
In your startup code (or DI container configuration), instantiate the concrete adapter and inject it wherever the use case is constructed. The use case itself never calls `new PostgresRepository()`.

**9. Write a unit test using the in-memory adapter.**
Confirm the use case behaves correctly with no database. The test should be fast (under 10 ms), require no environment setup, and cover the business rules — not the SQL.

**10. Write an integration test using the real adapter.**
Confirm the real adapter talks to the database correctly. This test may be slower and require a running database. Keep it separate from your unit tests (different test suite, different CI job if needed).

---

## Produce the Artifact

Take the three-layer design you built in Rung 2 — the one with Presentation, Business Logic, and Data Access layers — and perform the inversion on the data-access dependency. Here is the checklist for your self-check:

**Step 1: Find the violation.**
Open your business logic file. Find the import that pulls in an ORM model or database session. Note it: what class is imported, what method calls it makes.

**Step 2: Write the port.**
Create a file at `domain/ports/user_repository.py` (or the equivalent for your language and domain). Define an abstract interface with at least two methods: one for reading a user, one for persisting a user. Use only domain types (`User`, not `UserModel`). Do not import anything from SQLAlchemy, Django ORM, Mongoose, Prisma, or any other ORM.

**Step 3: Invert the use case.**
Modify the business logic class so it receives a `UserRepository` (the port) as a constructor argument. Remove the ORM import. The use case should now import only from `domain/`.

**Step 4: Build the Postgres adapter.**
Create `infrastructure/postgres_user_repository.py`. Implement the port. Import the ORM here. Map ORM rows to domain entities and back. Verify that the file in `domain/ports/` has no import from `infrastructure/`.

**Step 5: Build the in-memory adapter.**
Create `tests/fakes/in_memory_user_repository.py`. Implement the port using a plain dictionary. No database, no ORM.

**Step 6: Run a domain-only test.**
Write one test. Import the use case and the in-memory adapter only. Assert the business logic is correct. Run it: it should pass without any database connection string in your environment. Confirm the test time is under a second (ideally under 50 ms).

**Step 7: Check the import graph.**
Open your domain files. Search for any import that originates outside the domain package. There should be none. If you find one, that is the next dependency to invert.

When you can say "my domain package has zero imports from infrastructure, and I have a passing test that runs without a database," you have delivered the artifact.

---

## Pitfalls

**1. Putting the port in the infrastructure package.**
It is tempting to define the `UserRepository` interface inside `infrastructure/` alongside its implementations. This defeats the inversion — the domain would now have to import from infrastructure to get the interface it depends on, and the dependency arrow would still point outward.

*Fix:* The port lives in the domain. The adapter imports the port from the domain to implement it. Never the other way.

**2. Leaking ORM types across the boundary.**
You define a `UserRepository` port, but one of its methods returns a `UserModel` (the ORM row class) instead of a `User` (the domain entity). The use case is now implicitly coupled to the ORM even though the import is gone.

*Fix:* Every method signature on the port uses only types defined inside the domain. The adapter is responsible for all translation between ORM types and domain types. The domain never sees a `UserModel`.

**3. Anemic domain objects.**
You move the ORM out of the domain, but the domain entities become empty data bags — just fields with no methods and no invariants. All logic stays in the use-case layer. This is sometimes called the Anemic Domain Model anti-pattern. The entities carry data but enforce nothing.

*Fix:* Put business invariants on entities. If a `User` must always have a non-empty email address, enforce that in the `User` constructor or in a factory method on `User`. The use case should orchestrate, not validate primitive data.

**4. Over-abstracting every single external call.**
Some teams create ports for everything — a port for the random number generator, a port for the system clock, a port for logging. This is not wrong in principle (the system clock port is actually useful for deterministic testing), but it can become mechanical abstraction for its own sake.

*Fix:* Create a port when you have a real reason: you want to swap implementations, you want to test without the real thing, or the external thing has significant complexity you want to hide. Do not create ports for things that will never be swapped and that are trivial to call directly.

**5. Fat adapters with business logic.**
The Postgres adapter starts doing more than translating: it calculates derived fields, enforces business rules, or decides when to call one SQL query vs. another based on application-level conditions.

*Fix:* Adapters translate and communicate. They do not decide. Any logic that says "if this condition, do X differently" belongs in the use case or the domain, not the adapter. Move it inward.

**6. Confusing the in-memory adapter with the domain.**
You build an `InMemoryUserRepository` and start putting business logic into it — sorting, filtering, computing totals — so that it behaves exactly like the production SQL queries. Now the in-memory adapter is doing application work.

*Fix:* The in-memory adapter should be as dumb as possible — a thin wrapper around a dictionary or list. If the production adapter does server-side filtering, your test should pass data to the use case in a form that exercises the domain logic, not rely on the adapter to filter it.

**7. Skipping the composition root and using a service locator.**
Instead of injecting dependencies at construction time, the use case calls some global `Registry.get(UserRepository)` or `container.resolve(...)` internally. This hides the dependency and makes the code harder to reason about and test.

*Fix:* Inject through the constructor or a function parameter. Make dependencies explicit. The composition root is the only place that calls the registry.

**8. Not separating unit tests from integration tests.**
You build the in-memory adapter and write tests. You also write tests against the real database. But they run in the same suite, so every test run requires a database, and developers stop running tests locally.

*Fix:* Put integration tests in a separate directory (e.g., `tests/integration/`) and mark them to be skipped unless an environment variable is set. Unit tests (using in-memory adapters) should be runnable with a single command and no environment setup.

---

## Terms Used

- **Dependency Inversion Principle (DIP):** One of the SOLID principles. High-level modules should not depend on low-level modules. Both should depend on abstractions. Abstractions should not depend on details; details should depend on abstractions.

- **Port:** An interface or abstract type that the domain defines to describe what it needs from the outside world. The domain owns the port. It is expressed in domain vocabulary.

- **Adapter:** A concrete class that implements a port. Lives in the infrastructure layer. Allowed to import external libraries. Responsible for translating between the domain's language and the outside world's language.

- **Driving adapter (primary adapter):** An adapter that calls into the application. Examples: HTTP controller, CLI handler, gRPC endpoint, message queue consumer.

- **Driven adapter (secondary adapter):** An adapter that the application calls out to. Examples: Postgres repository, email sender, S3 file store, payment API client.

- **Hexagonal Architecture (Ports and Adapters):** Alistair Cockburn's name for this pattern. The domain is a hexagon; adapters plug into its faces. Emphasizes the distinction between driving and driven sides.

- **Clean Architecture:** Robert C. Martin's name for a similar pattern. Four concentric circles: Entities, Use Cases, Interface Adapters, Frameworks and Drivers. The Dependency Rule states all source-code dependencies must point inward.

- **Onion Architecture:** Jeffrey Palermo's name. Same concentric idea: Domain Model at center, surrounded by Domain Services, Application Services, and Infrastructure. Each ring may only depend on inner rings.

- **Dependency Rule:** The axiom of Clean Architecture — source-code import arrows can only point toward the center. Inner rings do not know outer rings exist.

- **In-memory adapter (fake/test double):** A concrete implementation of a port that stores data in memory (a dictionary or list) instead of in a real database. Used in unit tests so tests run without infrastructure.

- **Composition root:** The single place in an application (usually startup code) where concrete adapters are instantiated and injected into use cases. The only place that is allowed to know about every layer.

- **Dependency injection (DI):** Passing dependencies into a class from the outside (via constructor, method parameter, or DI container) rather than having the class create them itself.

- **Anemic domain model:** An anti-pattern where domain entities are empty data bags with no methods or invariants. All logic ends up in service or use-case classes, which then operate on the data like a procedural script.

- **Repository pattern:** A design pattern where data-access operations (find, save, delete) are encapsulated behind an interface that looks like an in-memory collection. In Hexagonal terms, the repository interface is a port; the SQL implementation is a driven adapter.

- **Domain entity:** An object in the domain model that has both data and identity. It enforces its own invariants (e.g., "email must be valid," "price must be positive"). Distinct from ORM model classes.

- **Use case (application service):** A single piece of application-level behavior — "place an order," "register a user," "send a weekly digest." It orchestrates domain entities and calls out to ports to do infrastructure work.

- **Interface Adapter layer:** In Clean Architecture, the layer that translates between the format most convenient for use cases/entities and the format most convenient for external agents (HTTP, databases, UIs).

---

## Going Deeper

**Practice before moving on:**

- Take a second dependency in your application — not the database, but something else: an email service, a file storage call, an external HTTP API. Apply the same five-step inversion: define the port in the domain, build the real adapter in infrastructure, build an in-memory fake for tests, inject via the composition root. Notice how the pattern repeats identically regardless of what the external thing is.

- Draw the import graph for your domain package. Use a tool like `pydeps` (Python), `madge` (Node.js/TypeScript), or `go mod graph` (Go), or just grep for import statements. Count the number of files in `domain/` that import anything from outside `domain/`. Your target is zero.

- Write a test that exercises an entire use-case flow — create a user, update their email, retrieve them — using only the in-memory adapter. Time it. It should feel instant. Compare that to running the same flow against a real database. Notice how much of your test suite could be this fast.

- Find a colleague's codebase (open source works too) and look at its test setup. Count how many tests require a running database. Then identify which of those tests are actually testing business logic rather than SQL queries. Those business-logic tests are the candidates for conversion to unit tests using in-memory adapters.

**Recommended reading and watching:**

- Alistair Cockburn's original "Hexagonal Architecture" article (2005, available on his website alistair.cockburn.us) — short, foundational, worth reading even if the vocabulary has evolved.
- Robert C. Martin's *Clean Architecture* (book, 2017) — verbose but thorough; chapters 17–23 are the core architecture material.
- Jeffrey Palermo's original Onion Architecture blog posts (2008) — a useful complement to Cockburn because Palermo makes the concentric-ring diagram explicit.
- The "Screaming Architecture" concept from Martin — the idea that your folder structure should reveal your domain (e.g., an invoicing system's top-level directories should be named `invoices`, `customers`, `payments` — not `controllers`, `models`, `views`). This is the natural extension of what you've learned here.

**Bridging to Rung 5 — The Modular Monolith:**

You now know how to protect the domain from infrastructure. The domain core is isolated. Adapters are swappable. Tests are fast.

But notice something: in the system you just built, everything is still one deployable unit. There is one process, one build, one set of tables. And the business capabilities — users, orders, invoices, notifications — are probably all mixed together inside that one domain. The repository ports for `User` and `Order` are siblings in the same package. The use cases for "place an order" and "send a notification" can call each other freely.

That freedom is a trap. As the codebase grows, use cases start depending on each other in tangled ways. The "place an order" use case begins importing from the notifications module, which imports from the billing module, which imports back from the orders module. You have dependency inversion at the infrastructure boundary, but no boundary at all between your business capabilities.

Rung 5 introduces the **Modular Monolith**: still one deployable unit, but organized so that business capabilities are vertical slices with hard boundaries between them. Each module owns its own domain model, its own ports, its own adapters. Modules communicate only through defined interfaces — not by importing each other's internals. The monolith stays a monolith (simple to deploy, simple to run locally, simple to debug), but now it is structured so that any one module could, in principle, be extracted into a separate service later — because the boundary is already there. The lesson you just learned — define the contract, point dependencies inward, keep the domain clean — is exactly the skill that makes the modular monolith work.
