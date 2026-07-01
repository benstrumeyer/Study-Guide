# Modules, Tooling, and Architecting Java Systems
> **Architect level**: The unit of concern is the whole system — its boundaries, its build graph, and its evolution over years.

**Tier:** Master  ·  **Lesson handle:** Take a multi-package application and harden it into a deliberately architected system: define clear module or package boundaries with enforced encapsulation, set up a reproducible build with a managed dependency graph, and write a short design note defending your boundary, versioning, and runtime-packaging choices.

---

## Intuition

Every lesson up to this point has focused on *what the JVM executes*: types, control flow, generics, streams, concurrency, memory models, garbage collection. This lesson shifts the frame entirely. Now the question is not "how does this code work?" but "how does this system hold together over years, across teams, and through dozens of dependency upgrades?"

Think of a city. Individual buildings are well-engineered — concrete is poured correctly, wiring is done to code. But a city is not just a pile of well-built buildings. It has zoning laws (modules), a road network (dependency graph), building codes enforced at permit time (the compiler and build tool), and neighborhood boundaries that ensure a hospital does not share a loading dock with a nightclub (encapsulation). When any of those systemic constraints are absent, the city degrades: roads become impassable, utility lines cross in dangerous ways, and expanding one district breaks another.

Java systems degrade the same way. A codebase that started as a tidy three-layer application becomes, over five years, a ball of mud where any class can reach any other class, nobody knows which transitive dependency is pulling in an old version of a logging library, and no one dares change a public utility class because forty unrelated modules depend on its internals. The module system, deliberate build tooling, and architectural discipline exist to prevent exactly that outcome.

The rung you are climbing here is the one where you stop being the person who *adds features* and start being the person who *decides what is allowed to touch what, and why*.

---

## What's actually happening

### The Module System

Java's module system (introduced in a major Java release as Project Jigsaw, now a stable part of the language — check current JDK docs for the version your team targets) adds a new unit above the package: the **module**. A module is a named, versioned collection of packages, declared in a file called `module-info.java` at the source root.

```java
// module-info.java
module com.example.payments {
    requires com.example.core;
    requires java.net.http;

    exports com.example.payments.api;
    // com.example.payments.internal is NOT exported — invisible to all other modules
}
```

Before modules existed, the JVM's only encapsulation boundary was `public/protected/package-private/private` on individual members. But `public` meant visible to the entire world — every JAR on the classpath could reach every public type. Modules close that gap. A type can be `public` within its module but entirely invisible outside it, because the package it lives in is not exported.

**Two module access modes exist:**

- `exports com.example.payments.api` — makes the package readable by any module that `requires` this one.
- `exports com.example.payments.api to com.example.gateway` — makes the package readable *only* by the named module. This is qualified export, useful for friend-module relationships inside a multi-module application.

**The classpath still works.** You do not have to convert your entire application to modules on day one. The JVM supports a migration path:

- Code compiled and run on the *classpath* (no `module-info.java`) runs in the **unnamed module**, which can read everything. Old behavior is preserved.
- Named modules on the *module path* (`--module-path`) get the encapsulation guarantees.
- A **automatic module** is a non-modular JAR placed on the module path. The JVM synthesizes a module name from the JAR filename and grants it `requires` access to everything. This is the migration ramp for libraries that have not yet added `module-info.java`.

**Reflection and encapsulation:** The module system blocks reflective access to non-exported packages by default. Code that used to do deep reflection into JDK internals (common in frameworks like Spring, Hibernate, and serialization libraries) must now be explicitly permitted with `opens` in the module descriptor, or `--add-opens` on the command line. This is the most common source of pain when migrating to a modular build.

### Build Tooling and the Dependency Graph

The two dominant build tools in Java are **Maven** and **Gradle**. Both manage the same fundamental problem: your code depends on libraries, those libraries depend on other libraries, and you need to know exactly which version of every transitive dependency ends up on the classpath at runtime.

**Maven** uses a declarative XML model (`pom.xml`). The build lifecycle (compile → test → package → install → deploy) is fixed; plugins attach to lifecycle phases. Dependency resolution follows a "nearest wins" rule: when two paths in the dependency graph lead to different versions of the same artifact, Maven picks the one closest to the project root in the tree. This is deterministic once the tree is resolved, but the result can surprise you if a transitive dependency is quietly downgraded.

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>core</artifactId>
    <version>2.3.1</version>
</dependency>
```

**Gradle** uses a Groovy or Kotlin DSL (`build.gradle` / `build.gradle.kts`). It models the build as a DAG of tasks rather than lifecycle phases, which makes incremental builds faster — Gradle can skip any task whose inputs and outputs have not changed. Dependency locking (`gradle dependencies --write-locks`) pins every resolved version to a lock file, which is committed to source control. A build that resolves identically on every machine, forever, is called a **reproducible build**. Gradle's locking mechanism is one of the cleanest ways to achieve it for Java projects.

**The Bill of Materials (BOM):** Both Maven and Gradle support importing a BOM — a special POM that declares a curated set of dependency versions. Spring Boot, Quarkus, and other platforms publish BOMs. When you import a BOM, you list dependencies without specifying versions; the BOM's curated versions are used. This is how large organizations avoid version-skew across dozens of microservices: one canonical BOM, maintained centrally, governs all downstream version choices.

```xml
<!-- Maven BOM import -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>${spring-boot.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### Packaging and Runtime Images

A Java application can be packaged in several ways:

- **Fat JAR (uber-JAR):** All dependencies are unpacked and repacked into a single JAR. Simple to deploy, but loses module boundaries, risks resource name collisions (two libraries with `META-INF/services/SomeInterface`), and creates large artifacts.

- **Thin JAR + dependency layer:** The application JAR is kept small; dependencies are on a separate classpath or a separate Docker layer. This is the pattern Docker-optimized Spring Boot builds use: a `BOOT-INF/lib/` layer changes infrequently (dependencies), while a `BOOT-INF/classes/` layer changes often (your code). Docker caches the dependency layer, so a code-only change produces a tiny image push.

- **jlink custom runtime image:** The `jlink` tool (part of the JDK) assembles a custom JRE containing only the JDK modules your application actually uses, plus your own modules. The result is a self-contained directory — no separate JDK installation needed — and can be significantly smaller than shipping the full JRE. Requires your application to be modular (all modules on the module path with `module-info.java`). Check current `jlink` documentation for flags and constraints.

- **Native image (GraalVM):** Ahead-of-time compilation to a native binary. Instant startup, low memory, but requires careful configuration for reflection, dynamic proxies, and resources (anything not visible at compile time must be declared in config files). Check GraalVM's current native-image documentation for the reachability metadata format and tooling.

### API and Library Design

When you are writing code that other teams or external consumers will depend on, you are building an API. APIs have a different lifecycle than internal code:

- **Semver discipline:** Use semantic versioning. A patch release fixes bugs without changing behavior; a minor release adds backward-compatible features; a major release is allowed to break compatibility. Declare your versioning policy, follow it, and document it. Consumers build automation around these signals.

- **@Deprecated with a replacement:** When you deprecate an API, always say *what to use instead*. A deprecation without a migration path is just noise. In modern Java, `@Deprecated(since = "2.0", forRemoval = true)` gives tooling and humans both the signal they need.

- **Sealed and non-sealed types as API contracts:** A `sealed interface` in your public API tells consumers exactly which implementations exist. This is a deliberate commitment: you are saying "this hierarchy is closed." Use it when you own all implementations. Use `non-sealed` when you want to re-open a branch of the hierarchy to external extension. (See L6 for sealed types.)

- **Binary vs. source compatibility:** A change that compiles against the old API (source compatibility) may still break at link time if the class file signatures changed (binary incompatibility). Removing a method is both source- and binary-incompatible. Changing a method's return type from `int` to `long` is source-compatible (usually) but binary-incompatible. Tools like the `japicmp` Maven plugin or the `clirr` plugin can automate binary compatibility checking in CI.

### JVM Language Interop

The JVM runs more than Java. Kotlin, Scala, Groovy, and Clojure all compile to JVM bytecode and can call Java code and be called from Java with varying degrees of friction:

- **Kotlin** is the closest to Java. Kotlin code compiles to the same bytecode; Kotlin and Java files can coexist in the same Gradle project and call each other directly. Kotlin's type system distinguishes nullable and non-nullable types, which means a Kotlin function declared to return `String` (non-nullable) will add a null check at the call site when called from Java. The interop is generally seamless, with a few annotation conventions (`@JvmStatic`, `@JvmField`, `@JvmOverloads`) that smooth rough edges.

- **Scala** compiles to JVM bytecode but uses many Scala-specific runtime types (tuples, options, collections) that have no direct Java equivalent. Calling Scala from Java is possible but awkward without explicit Java-friendly adapter layers.

- **Groovy** is dynamically typed by default. It compiles to JVM bytecode; its classes are usable from Java, but the dynamic dispatch means the type system does not help you.

The practical architect-level takeaway: Kotlin+Java interop is smooth enough to mix in a single multi-module build without heroics. Other JVM languages are better treated as separate compilation units with explicitly designed interop boundaries.

### Making Architectural Decisions for Long-Lived Systems

Architecture is largely the practice of deciding *what cannot touch what*, and *why*, and *writing it down*. The tools for this in Java:

- **Module boundaries** (hard: enforced by the compiler and JVM)
- **Package conventions** (soft: enforced by team discipline and optionally by ArchUnit tests)
- **ADRs** (Architectural Decision Records): short prose documents, typically kept in source control alongside the code, that record a decision, its context, the alternatives considered, and the rationale. Not a design document — not forward-looking. A record of a decision already made, and why.

**ArchUnit** deserves special mention. It is a library that lets you write JUnit tests that assert structural properties of your codebase:

```java
@Test
void domain_should_not_depend_on_infrastructure() {
    noClasses()
        .that().resideInAPackage("..domain..")
        .should().dependOnClassesThat()
        .resideInAPackage("..infrastructure..")
        .check(importedClasses);
}
```

These tests run in CI and fail the build if someone violates an architectural rule. They are a lightweight alternative to hard module enforcement, particularly useful when migrating an existing codebase toward cleaner boundaries incrementally.

---

## The workflow (copy this)

This is the procedure for hardening a multi-package application into an intentionally architected system.

**1. Draw the boundary map first, on paper.**

Before touching code, list every package in your application and assign it a layer: `api`, `domain`, `application`, `infrastructure`, or whatever layering makes sense for your domain. Draw the allowed dependency arrows (typically: api ← domain ← application ← infrastructure, with domain having zero outward dependencies on infrastructure). Any arrow that goes the wrong direction is a violation you need to fix or justify.

**2. Add `module-info.java` files (or ArchUnit rules if not modularizing yet).**

For each logical module (matching a Maven/Gradle subproject), create `module-info.java`:

```java
module com.example.domain {
    // No outbound requires on infrastructure — the boundary is enforced
    exports com.example.domain.model;
    exports com.example.domain.ports;
}
```

If your dependencies are not yet modular (common with older libraries), place them on the module path as automatic modules and document which ones you expect to migrate.

**3. Audit the dependency graph.**

Run `mvn dependency:tree` or `gradle dependencies`. Look for:
- Version conflicts (two versions of the same library on the graph).
- Unexpected transitive dependencies (a library pulling in something you did not intend).
- `compile`-scoped dependencies that should be `runtime` or `test`.

Add `<exclusion>` (Maven) or `exclude` (Gradle) for transitive dependencies you explicitly do not want. Pin versions via `<dependencyManagement>` or a BOM.

**4. Enable dependency locking.**

In Gradle, add `dependencyLocking { lockAllConfigurations() }` and run `./gradlew dependencies --write-locks`. Commit the lock files. Now every build resolves identically. In Maven, use the `maven-dependency-plugin`'s `dependency:resolve` in combination with a pinned `<dependencyManagement>` block to achieve similar determinism.

**5. Set up reproducible build flags.**

In Maven, add `<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>` and enable the `maven-jar-plugin`'s reproducible mode. In Gradle, enable `tasks.withType<AbstractArchiveTask>().configureEach { isPreserveFileTimestamps = false; isReproducibleFileOrder = true }`. Check current Maven and Gradle documentation for the exact flags — this area evolves as tools mature.

**6. Choose a packaging strategy and justify it.**

Decide: fat JAR, thin JAR + layers, jlink image, or native image. Write down the decision and its rationale (see step 8). Build the packaging step into your build file explicitly, not as an afterthought.

**7. Add ArchUnit tests for every architectural rule.**

One test per rule. Keep them in a dedicated test class (`ArchitectureTest.java`). The tests are documentation and enforcement simultaneously. They should cover:
- Layer dependency directions.
- Naming conventions (all classes in `..infrastructure..` implement an interface from `..domain.ports..`).
- Any rule you would otherwise put in a wiki page that nobody reads.

**8. Write the design note (ADR).**

A single short file (`docs/adr/001-module-and-packaging-strategy.md`) covering:
- **Context:** What shape is the system? Who are its consumers? What is the expected lifespan?
- **Decision:** What module/packaging/dependency-management approach did you choose?
- **Alternatives considered:** What else was on the table?
- **Rationale:** Why this choice over the alternatives?
- **Consequences:** What does this decision make easy? What does it make harder?

---

## Produce the artifact

Below is a skeleton of the deliverable: a two-module Gradle project (Kotlin DSL), with `module-info.java` for each module, an ArchUnit test, and an ADR stub. Fill in the domain logic; the structure is what matters here.

### Project layout

```
my-system/
├── settings.gradle.kts
├── build.gradle.kts          (root, no source)
├── domain/
│   ├── build.gradle.kts
│   └── src/main/java/
│       ├── module-info.java
│       └── com/example/domain/
│           ├── model/
│           │   └── Order.java
│           └── ports/
│               └── OrderRepository.java   (interface)
├── infrastructure/
│   ├── build.gradle.kts
│   └── src/main/java/
│       ├── module-info.java
│       └── com/example/infra/
│           └── persistence/
│               └── InMemoryOrderRepository.java
└── docs/adr/
    └── 001-module-and-packaging-strategy.md
```

### `settings.gradle.kts`

```kotlin
rootProject.name = "my-system"
include("domain", "infrastructure")
```

### Root `build.gradle.kts`

```kotlin
plugins {
    java apply false
}

subprojects {
    apply(plugin = "java")

    java {
        toolchain {
            languageVersion.set(JavaLanguageVersion.of(21)) // verify target version
        }
    }

    repositories {
        mavenCentral()
    }

    // Reproducible archives
    tasks.withType<AbstractArchiveTask>().configureEach {
        isPreserveFileTimestamps = false
        isReproducibleFileOrder = true
    }

    // Dependency locking (run ./gradlew dependencies --write-locks to generate)
    dependencyLocking {
        lockAllConfigurations()
    }
}
```

### `domain/build.gradle.kts`

```kotlin
dependencies {
    // Domain has NO dependency on infrastructure — enforced by module-info.java
    // and by ArchUnit tests
    testImplementation("org.junit.jupiter:junit-jupiter:5.+")
    testImplementation("com.tngtech.archunit:archunit-junit5:1.+")
}
```

### `domain/src/main/java/module-info.java`

```java
module com.example.domain {
    // No requires on infrastructure — the boundary is explicit
    exports com.example.domain.model;
    exports com.example.domain.ports;
}
```

### `com/example/domain/model/Order.java`

```java
package com.example.domain.model;

import java.util.UUID;

// A record (L6) — data-only, no infrastructure concerns
public record Order(UUID id, String customerId, long amountCents) {
    public Order {
        if (amountCents < 0) throw new IllegalArgumentException("Amount must be non-negative");
    }
}
```

### `com/example/domain/ports/OrderRepository.java`

```java
package com.example.domain.ports;

import com.example.domain.model.Order;
import java.util.Optional;
import java.util.UUID;

// Port: defined in domain, implemented in infrastructure
public interface OrderRepository {
    void save(Order order);
    Optional<Order> findById(UUID id);
}
```

### `infrastructure/build.gradle.kts`

```kotlin
dependencies {
    implementation(project(":domain"))
    // DB driver, HTTP client, etc. would go here
}
```

### `infrastructure/src/main/java/module-info.java`

```java
module com.example.infrastructure {
    requires com.example.domain;
    // Not exported — infrastructure is an implementation detail
}
```

### `com/example/infra/persistence/InMemoryOrderRepository.java`

```java
package com.example.infra.persistence;

import com.example.domain.model.Order;
import com.example.domain.ports.OrderRepository;

import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

public class InMemoryOrderRepository implements OrderRepository {
    private final Map<UUID, Order> store = new ConcurrentHashMap<>();

    @Override
    public void save(Order order) {
        store.put(order.id(), order);
    }

    @Override
    public Optional<Order> findById(UUID id) {
        return Optional.ofNullable(store.get(id));
    }
}
```

### `domain/src/test/java/com/example/ArchitectureTest.java`

```java
package com.example;

import com.tngtech.archunit.core.domain.JavaClasses;
import com.tngtech.archunit.core.importer.ClassFileImporter;
import com.tngtech.archunit.lang.ArchRule;
import org.junit.jupiter.api.Test;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;

class ArchitectureTest {

    private final JavaClasses allClasses = new ClassFileImporter()
            .importPackages("com.example");

    @Test
    void domain_must_not_depend_on_infrastructure() {
        ArchRule rule = noClasses()
                .that().resideInAPackage("..domain..")
                .should().dependOnClassesThat()
                .resideInAPackage("..infra..");
        rule.check(allClasses);
    }

    @Test
    void infrastructure_must_implement_domain_ports() {
        // All classes in ..infra.persistence.. must implement something from ..domain.ports..
        // (illustrative — adjust the predicate to fit your actual rules)
        noClasses()
                .that().resideInAPackage("..infra.persistence..")
                .and().areNotInterfaces()
                .should().dependOnClassesThat()
                .resideOutsideOfPackages("..domain..", "java..", "javax..")
                .check(allClasses);
    }
}
```

### `docs/adr/001-module-and-packaging-strategy.md`

```markdown
# ADR 001 — Module Boundaries and Packaging Strategy

**Status:** Accepted  
**Date:** 2026-06-13  
**Authors:** [your name]

## Context

This system is a long-lived order-processing backend expected to evolve over several years,
maintained by a small team. It has a domain core (Order, OrderRepository) and an infrastructure
layer (persistence, HTTP adapters). We need to prevent the domain from being polluted with
infrastructure concerns as the codebase grows.

## Decision

We use two Gradle subprojects (`domain` and `infrastructure`), each with a `module-info.java`
defining explicit exports. The domain module exports only `model` and `ports` packages;
the infrastructure module exports nothing (it is the leaf). Architectural rules are enforced
by ArchUnit tests in CI.

For packaging, we produce a thin application JAR with dependencies on a separate classpath,
layered in the Docker image so dependency layers are cached separately from application code.
We do not use jlink at this time because several key dependencies are not fully modular yet.

## Alternatives considered

1. **Single-module project with package conventions only (no module-info.java):** Simpler to set
   up, but provides no compiler-enforced boundary. ArchUnit tests can compensate, but they run
   only in test — the compiler still permits violations.

2. **jlink custom runtime image:** Desirable for size and startup. Deferred until the dependency
   graph is fully modular (track in issue #47).

3. **GraalVM native image:** Not appropriate yet — the reflection surface of our framework
   dependencies is not fully declared. Re-evaluate when GraalVM reachability metadata for our
   dependency set is stable.

## Rationale

The module system's compiler-enforced boundary is the strongest guarantee available. ArchUnit
adds a second enforcement layer for rules that modules cannot express (e.g., naming conventions).
Thin-JAR layering is the lowest-friction packaging option given current dependencies.

## Consequences

- Positive: Dependency direction is enforced at compile time. New engineers cannot accidentally
  add an infrastructure import to domain code — the build simply fails.
- Positive: Docker builds are fast for code-only changes because the dependency layer is cached.
- Negative: Adding a new module requires a new `module-info.java` and a Gradle subproject.
  Slight overhead per module.
- Negative: Reflection-heavy frameworks (e.g., serialization libraries) may require
  `opens` declarations as we add them. This must be tracked per dependency.
```

---

## Pitfalls

**Pitfall 1: Putting `module-info.java` in a subpackage.**

The `module-info.java` file must be at the root of the source tree for the module (e.g., `src/main/java/module-info.java`), not inside a package directory. If you place it inside a package (e.g., `src/main/java/com/example/module-info.java`), the compiler either rejects it or treats it as a regular file. Fix: always place it at the source root.

**Pitfall 2: Assuming "it compiles on the classpath" means "it will work on the module path."**

Many libraries use reflection to access internal JDK types (`sun.misc.Unsafe`, `com.sun.xml.*`, etc.). These worked on the classpath under the old regime but fail with `InaccessibleObjectException` on the module path. Fix: audit your dependency tree before migrating; add `--add-opens` as a stopgap while filing issues with the upstream libraries for proper modular support.

**Pitfall 3: Version conflicts hidden by "nearest wins."**

Maven's nearest-wins resolution can silently downgrade a transitive dependency to an older version. You discover this at runtime, not compile time. Fix: run `mvn dependency:tree` and inspect. Use `<dependencyManagement>` to explicitly pin the version you want, overriding the resolution algorithm. In Gradle, `resolutionStrategy.force(...)` is the equivalent.

**Pitfall 4: Fat JAR resource collisions.**

When two libraries each include `META-INF/services/com.example.SomeInterface`, packing them into a fat JAR loses one silently. The JVM finds only the first one. Fix: use the Maven Shade Plugin's or the Gradle Shadow Plugin's `mergeServiceFiles()` transformer to concatenate service files rather than clobber them. Or avoid fat JARs and use layered packaging instead.

**Pitfall 5: Treating ArchUnit tests as optional.**

Teams often add ArchUnit rules, then let them become stale or skip them in CI. The rules only work if they run on every merge. Fix: keep ArchUnit tests in the same test source set as unit tests so they run unconditionally. If a rule becomes obsolete, delete it explicitly (and write a note in the commit message explaining why the rule was removed).

**Pitfall 6: Writing an ADR *after* the decision is reversed.**

ADRs are only useful if they are written close to the time the decision is made, when context is fresh. A document written six months later is archaeology, not memory. Fix: establish a team norm that any significant structural decision (module boundary, packaging strategy, library addition for a new concern) triggers a short ADR before or during the PR that implements it.

**Pitfall 7: Over-modularizing prematurely.**

Fine-grained modules add overhead: each needs a `module-info.java`, its own build configuration, and careful export decisions. A system with twenty modules that should be three is harder to work with than a monolith. Fix: start with coarse-grained modules aligned to major architectural layers (domain, infrastructure, api). Split only when a module grows so large it has distinct consumers with different access needs.

**Pitfall 8: Forgetting that `opens` is a runtime concept, not compile-time.**

`exports` controls compile-time visibility. `opens` controls runtime reflective access (needed for frameworks that use reflection to wire dependencies, deserialize JSON, etc.). You can have a package that is exported (visible to compile against) but not opened (not reflectively accessible at runtime), or opened but not exported (only reflective, not direct code access). Fix: know what your framework actually needs. Most annotation-processing frameworks need `opens`; most code-only libraries need only `exports`.

---

## Terms used

**Module (Java):** A named set of packages with an explicit `module-info.java` declaring what it requires and what it exports. The fundamental encapsulation unit above the package.

**`module-info.java`:** The descriptor file for a Java module. Must be at the source root. Declares the module's name, its `requires`, `exports`, and `opens` clauses.

**Named module:** A module with a `module-info.java`. Gets full encapsulation guarantees on the module path.

**Unnamed module:** All code on the classpath (no `module-info.java`). Can read everything; has no encapsulation. Exists for backward compatibility.

**Automatic module:** A non-modular JAR placed on the module path. Gets a synthetic module name (derived from the JAR filename), can read everything, can be required by other modules. A migration ramp for libraries not yet modular.

**`exports`:** Grants compile-time and runtime access to a package to other modules. Optionally qualified to specific named modules.

**`opens`:** Grants reflective access to a package at runtime. Does not grant compile-time access. Used for framework reflection.

**Classpath vs. module path:** Two different ways to present JARs to the JVM. Classpath: old behavior, everything visible, unnamed module. Module path: new behavior, encapsulation enforced, named modules.

**Dependency graph:** The directed acyclic graph of all direct and transitive dependencies of your project, resolved to specific versions.

**BOM (Bill of Materials):** A special POM that curates a set of dependency versions. Consumers import it to get a consistent, pre-validated set of versions without specifying each individually.

**Reproducible build:** A build that produces bit-for-bit identical output given the same source, regardless of machine, timestamp, or environment. Achieved via dependency locking, reproducible archive settings, and fixed toolchain versions.

**Dependency locking:** Recording the exact resolved version of every dependency in a lock file, committed to source control. Prevents silent version drift.

**Fat JAR (uber-JAR):** A single JAR containing the application and all its dependencies, unpacked and repacked together.

**jlink:** A JDK tool that assembles a custom runtime image containing only the JDK modules your application uses. Produces a self-contained, smaller runtime directory.

**ArchUnit:** A library for writing JUnit tests that assert structural properties of Java code (package dependencies, naming conventions, class hierarchy rules). Tests run in CI to enforce architecture automatically.

**ADR (Architectural Decision Record):** A short document recording a significant architectural decision: its context, the decision made, alternatives considered, and the rationale. Kept in source control.

**Semantic versioning (semver):** A versioning scheme (`MAJOR.MINOR.PATCH`) where patch = bug fixes, minor = backward-compatible additions, major = breaking changes. A published commitment to consumers about compatibility.

**Binary compatibility:** Whether code compiled against an old version of a library will link and run correctly against a new version without recompilation. Distinct from source compatibility.

**`japicmp`:** A tool for detecting binary and source compatibility breaks between two versions of a library. Can be run as a Maven plugin or standalone.

**Ports-and-adapters (hexagonal architecture):** An architectural pattern where the domain defines `ports` (interfaces) and infrastructure provides `adapters` (implementations). Keeps domain logic independent of I/O, frameworks, and databases.

---

## Going deeper

**Java Module System deep dive:** The official JDK documentation on the module system (`java.lang.module`, `jlink`, `jmod`) is the authoritative source. The Project Jigsaw design documents explain the rationale for each design choice. Read them before making module boundary decisions for a large system.

**Gradle and Maven official docs:** Both tools evolve rapidly. Gradle's dependency locking, version catalogs, and convention plugins are the areas most likely to have changed since any book was written — go to the official docs.

**ArchUnit user guide:** The ArchUnit library has thorough documentation with patterns for common architectural styles (layered, hexagonal, onion). Worth reading end-to-end before writing your first rule set.

**Semantic versioning specification:** `semver.org` is the canonical reference. Read it fully — the edge cases around pre-release versions and build metadata matter when you are publishing a library.

**GraalVM native image reachability metadata:** As native compilation matures, the ecosystem around declarative reflection config is stabilizing. The GraalVM documentation on reachability metadata and the GraalVM reachability metadata repository are the current references.

**ADR practice:** Michael Nygard's original ADR proposal (widely available as a blog post) is the concise canonical form. The `adr-tools` CLI automates the file-creation workflow. Thoughtworks Technology Radar has covered ADRs favorably for years — their entries provide good justification language.

---

*This is the final rung of the Java — Language and JVM curriculum. You have traveled from primitive types and the object model (L1) through the JVM's runtime internals (L9) and now to the architectural concerns that determine whether a Java system is maintainable a decade from now. The next body of knowledge to pursue is platform-specific: Spring or Quarkus for application frameworks, Kafka or gRPC for distributed systems, or Kubernetes for runtime operations — each of which assumes the language and JVM mastery you now carry.*
