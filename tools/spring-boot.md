# Spring Boot

> An opinionated auto-configuration layer over Spring Framework that resolves your dependency graph at **runtime**, by scanning the classpath and reflecting over what it finds — which is simultaneously why its ecosystem is the deepest on the JVM and why its startup is the heaviest. **Concept guide:** [java](../java/_index.md) in the study-guides workspace. There is no `spring` concept guide yet — Spring itself is not covered there, so this file is the whole story.

All claims below verified against official docs (spring.io, openjdk.org, quarkus.io, micronaut.io, helidon.io, adoptium.net, graalvm.org) on 2026-09-04. Sources in [Further Reading](#further-reading).

## The axis that splits the whole landscape

Every JVM web framework answers one question, and its answer determines everything else about it: **when do you resolve the dependency graph?**

Spring's answer, inherited from 2003, is *at runtime, on every boot*. You annotate a class `@Service`, Spring scans the classpath for it, reflects over its constructor, works out what to inject, builds a proxy where AOP is needed, and assembles an `ApplicationContext` in memory. Nothing about your wiring exists until the JVM is already running. This was a radical improvement over hand-written XML factories and EJB deployment descriptors, and it bought two enormous things:

1. **Conditional configuration.** Because wiring happens at runtime, Spring can decide *at boot* what to wire based on what is on the classpath. That is the entire mechanism behind auto-configuration: put `spring-boot-starter-data-jpa` on the classpath and a `DataSource`, an `EntityManagerFactory`, and a transaction manager appear, because a `@ConditionalOnClass` said so. No code, no config.
2. **An ecosystem that composes.** Any library can ship its own auto-configuration and participate. Twenty years of that compounding is why Spring's third-party depth is not close to matched.

The cost is paid on every single start: classpath scanning, reflection, proxy generation, and a graph that must be rebuilt from scratch each time. That was irrelevant when a deploy meant one long-lived app server. It became a line item when a deploy meant a container that a scheduler might start and kill a hundred times a day, or a function billed by the millisecond.

Quarkus and Micronaut are the JVM's answer to that bill. They move dependency injection to **compile time**. An annotation processor runs during `javac`, resolves the graph, and *generates the wiring as ordinary Java code*. At runtime there is no scanning and no reflection — just constructors calling constructors. Micronaut states the design goal directly: "Minimal use of reflection," "Minimal use of proxies," "No runtime bytecode generation." Quarkus calls its version "compile time boot."

This buys two things and costs one:

- **Fast startup and low RSS**, because the expensive work already happened and shipped in the jar.
- **Native-image compatibility**, which is the bigger prize. GraalVM Native Image compiles under a **closed-world assumption**: it statically determines every reachable class and method, and "the analysis does not run your application." A framework that discovers its own wiring by reflecting at runtime is exactly what a closed-world analyzer cannot see. A framework that generated that wiring as plain code at build time is trivially analyzable.
- **The cost is dynamism.** Compile-time DI cannot decide at boot what to wire based on runtime conditions, so the conditional-auto-configuration trick that makes Spring feel magic is weaker, and the ecosystem of drop-in third-party integrations is correspondingly thinner.

Spring's counter-move is **Spring AOT**: a build-time step that converts `@Configuration` classes and `@Bean` methods "into direct Java code at build-time instead of using reflection at runtime," pre-generates cglib proxies, and emits GraalVM hint files (`reflect-config.json`, `resource-config.json`, `proxy-config.json`, `serialization-config.json`, `jni-config.json`) under `META-INF/native-image/`. It works. It also imports the closed-world constraints wholesale — see [GraalVM Native Image](#graalvm-native-image-the-same-question-answered-at-build-time) below.

Read the comparison table with that one question in hand and the rest of the table stops looking like a list of features.

## JVM Web Framework Comparison

The first six columns are JVM frameworks and are genuinely substitutable for each other. The last three are outside the JVM entirely and are here as contrast — to show which of Spring's properties are *Spring* choices, which are *JVM* choices, and which are just what server frameworks look like.

| | **Spring Boot** | **Quarkus** | **Micronaut** | **Helidon** | **Dropwizard** | **Jakarta EE** | *ASP.NET Core* | *Express / NestJS* | *Go (net/http)* |
|---|---|---|---|---|---|---|---|---|---|
| **Current release** | 4.1.1 | 3.39.x | 5.1.3 | 4.5.0 | 5.0.2 | Jakarta EE 11 (12 in development) | .NET 10 | — | — |
| **Runtime baseline** | Java 17 min, tested through Java 26 | JDK 17+ | **Java 25** (Micronaut 5.0 raised the baseline) | Java with virtual threads (Helidon 4+) | Java 17 min (forced by Jetty 12) | Per-spec; EE 11 targets modern LTS JDKs | .NET 10 LTS (to Nov 2028) | Node LTS | Go toolchain |
| **When DI is resolved** | **Runtime** — classpath scan + reflection into an `ApplicationContext` | **Build time** — extensions process metadata during compilation | **Build time** — annotation processors generate injection + AOP metadata | SE: none (explicit wiring). MP: CDI at runtime | Explicit — you write the wiring in `run()` | CDI at runtime | Runtime container; source generators opt-in | Runtime (NestJS reflects on decorators) | None — you pass structs |
| **Reflection at startup** | Heavy, and grows with codebase size | Minimal | Minimal; startup work "stays flat as the codebase grows" | SE: none. MP: CDI-level | Low | CDI-level | Moderate | Moderate (NestJS) | None |
| **Native image** | Supported via Spring AOT + GraalVM Community 25 / Native Build Tools 1.1.8 | First-class; the framework was designed around it | First-class; vendor sample: 235 ms JVM start -> **15 ms** native, 356 MB -> **42 MB** | Supported (also JLink) | Not a design goal | Vendor-dependent | .NET Native AOT — **Minimal APIs only** (MVC, Blazor Server, Session, OData unsupported) | No | Native by default |
| **Default concurrency** | Blocking servlet threads; virtual threads via one property; WebFlux for reactive | Reactive core (Vert.x/Netty) with `@RunOnVirtualThread` for imperative code | Netty, non-blocking; virtual thread support | **Virtual threads throughout** — "the world's first web server written from scratch that is fully based on virtual threads" | Blocking Jetty thread pool | Blocking servlet threads | `async`/`await` over a thread pool | Single-threaded event loop | Goroutines |
| **Config** | `application.yml` + `@ConfigurationProperties` + profiles, with a documented property-source precedence | MicroProfile Config (`application.properties`), build-time vs runtime properties are **distinct** | `application.yml`, immutable `@ConfigurationProperties` | MicroProfile Config | A single YAML file bound to a typed `Configuration` class you write | MicroProfile Config / JNDI | `appsettings.json` + `IOptions<T>` | `.env` + whatever you pick | `flag` / env, hand-rolled |
| **What you get for free** | Enormous: Data, Security, Batch, Integration, Cloud, Actuator, Kafka, and a decade of third-party starters | Large and growing, curated as "extensions" | Moderate, curated | MicroProfile spec surface | Deliberately small: Jetty, Jersey, Jackson, Metrics, Logback/SLF4J, Hibernate Validator, JDBI, Liquibase | The spec surface, nothing more | Large first-party, thinner third-party | Vast but unopinionated | Small stdlib, assemble it yourself |
| **Build tool** | Maven 3.6.3+ or Gradle 8.14 / 9.x | Maven (3.9.16 in the getting-started guide) or Gradle | Maven or Gradle | Maven | Maven | Maven | MSBuild | npm/pnpm | `go build` |
| **Support policy** | Majors "at least 3 years from the release date," minors "at least 12 months," plus commercial extension | Community + Red Hat commercial (Red Hat Build of Quarkus) | Community + Object Computing commercial | Community + Oracle commercial | Community | Per-vendor | LTS 3 yrs / STS 2 yrs | Per Node LTS | Two most recent majors |
| **Pick it when** | The problem is already solved by a starter, and boot time is amortized over a long-lived process | You want Spring-shaped ergonomics with a native-image-first runtime | Startup cost must be flat and provably reflection-free | You want virtual threads as the *architecture*, not a flag | You want a small, legible, boring stack you fully understand | You are contractually bound to the spec or a vendor app server | — | — | — |
| **Avoid it when** | You are on a scale-to-zero or per-invocation billing model and have not measured boot | You need a third-party integration nobody wrote an extension for | Same, more so | You need Spring's ecosystem breadth | You want batteries included | You want velocity | — | — | — |

**The honest summary:** Spring Boot trades milliseconds at boot for years of other people's solved problems. That is a good trade for a long-running service and a bad one for a function invoked cold. Nothing about the JVM forces you to choose — Helidon and Micronaut prove that — but Spring's *particular* architecture does.

## Spring Framework vs Spring Boot vs Spring Cloud

These three get used as synonyms constantly, including by people shipping them. They are three distinct layers and knowing which one owns a behaviour is the difference between reading the right docs and reading the wrong ones for an hour.

| | Definition | Example |
|---|---|---|
| **Spring Framework** | The actual container and programming model: the `ApplicationContext`, dependency injection, AOP, transactions, Spring MVC, WebFlux, `RestClient`. It has **no opinions about how you assemble an app** — historically you wired it by hand with XML or `@Configuration`. Spring Boot 4.1.1 requires Spring Framework 7.0.9 or above. | `@Component`, `@Transactional`, `@RestController`, `RouterFunction<ServerResponse>`. Spring MVC's functional style (`WebMvc.fn`) lives here, not in Boot. |
| **Spring Boot** | A *convention layer on top of* Spring Framework. It contributes exactly three things: **auto-configuration** (conditionally define beans based on the classpath), **starters** (curated dependency sets), and an **embedded server + executable jar** so `java -jar` is the whole deploy. It adds no new programming model. | `@SpringBootApplication`, `spring-boot-starter-webmvc`, `application.yml`, Actuator endpoints. |
| **Spring Cloud** | A separate release train of *distributed-systems* patterns layered on Boot: config server, gateway, service discovery, declarative HTTP clients, event streaming. Versioned independently — currently **2025.1.3 ("Oakwood")**, compatible with Boot 4.0.x and 4.1.x. Most single-service applications need **none of it**. | Spring Cloud Config, Spring Cloud Gateway, Spring Cloud Stream, Spring Cloud OpenFeign. |

**Synthesis:** if the thing you are debugging is a bean that exists or does not exist, that is Boot's auto-configuration. If it is what the bean *does*, that is Framework. If it is talking to another service's registry, that is Cloud. Search accordingly.

## Starter vs Auto-configuration vs `@ConfigurationProperties` vs Profile

The four moving parts of "it just works," in the order they fire.

| | Definition | Example |
|---|---|---|
| **Starter** | A dependency with (almost) no code — a POM that transitively pulls a curated, version-aligned set of jars. It does nothing at runtime. Its entire job is to **put things on the classpath** so the next step can react. Versions come from the `spring-boot-dependencies` BOM, which is why you write starters without version numbers. | `spring-boot-starter-webmvc` (as of 4.x — `spring-boot-starter-web` is deprecated in favour of it), `spring-boot-starter-data-jpa`, `spring-boot-starter-validation`, `spring-boot-starter-security`, `spring-boot-starter-actuator`, `spring-boot-starter-test`. |
| **Auto-configuration** | Conditional `@Configuration` classes that Boot evaluates at startup and applies **only if their conditions hold** — typically "is this class on the classpath?" and "has the user not already defined this bean?" This is the actual magic, and it is only possible because Spring wires at runtime. | `@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`. Run with `--debug` to print the *condition evaluation report*: every auto-configuration that matched, and every one that did not, with the reason. |
| **`@ConfigurationProperties`** | Type-safe binding of a whole config subtree onto a POJO/record, validated and relaxed-bound (`my.api-key`, `MY_APIKEY`, and `my.apiKey` all hit `apiKey`). Prefer it over scattering `@Value("${...}")` — one object, one place, one validation pass, and it shows up in Actuator. | `@ConfigurationProperties(prefix = "app.billing")` on a record, enabled by `@EnableConfigurationProperties` or `@ConfigurationPropertiesScan`. Pair with Jakarta Bean Validation (`@NotBlank`) to **fail the boot** rather than fail the first request. |
| **Profile** | A named set of beans and property files activated by `spring.profiles.active`. Controls *which* configuration applies, not *what* it means. `application-prod.yml` overlays `application.yml`. | `@Profile("!test")` on a bean; `SPRING_PROFILES_ACTIVE=prod`. Note that `@Profile` is one of the things GraalVM native images constrain — beans are fixed at build time. |

**Synthesis:** starter puts it on the classpath -> auto-configuration notices and defines beans -> `@ConfigurationProperties` binds your YAML into them -> profiles pick which YAML. When something is configured differently than you expect, walk that chain in order; the answer is almost always at step two, and `--debug` prints step two.

## Virtual Threads vs Reactive vs Platform Thread Pool

This is the most consequential change to the JVM concurrency story in a decade, and it retroactively demotes a lot of hard-won reactive code to unnecessary complexity.

The problem virtual threads solve: the classic servlet model gives each request an **OS thread**, which is expensive (~1 MB of stack, a scheduler entry), so you pool a few hundred of them. Under I/O-bound load those threads spend their lives blocked on sockets — you exhaust the pool while the CPU idles. The 2010s answer was **reactive**: never block, express everything as a callback chain or a `Mono`/`Flux` pipeline, and multiplex thousands of in-flight requests over a handful of event-loop threads. It works, and the price is that you lose the call stack, the debugger, the profiler, thread-locals, and `try`/`catch`, and every library in the path has to be reactive too or the whole thing collapses back to blocking.

**JEP 444 (Virtual Threads) was delivered in JDK 21** and removes the premise. A virtual thread "runs Java code on an underlying OS thread but does not capture the OS thread for the code's entire lifetime" — it unmounts when it blocks. You get "millions" of them, keep ordinary blocking, sequential code, and keep your stack traces and debuggers.

| | Definition | Example |
|---|---|---|
| **Platform thread pool** | One OS thread per in-flight request, drawn from a bounded pool. Simple, debuggable, and the pool size *is* your concurrency ceiling regardless of how idle the CPU is. | Tomcat's default executor. Spring Boot's default model, and still the right one for CPU-bound work. |
| **Virtual threads (Loom)** | Lightweight threads scheduled by the JVM onto a small pool of carrier threads, unmounting on blocking I/O. Requires **Java 21+**. In Spring Boot: **`spring.threads.virtual.enabled=true`**, which swaps in a `SimpleAsyncTaskExecutor` and `SimpleAsyncTaskScheduler` that use virtual threads (and, per the docs, "will ignore any pooling related properties"). Boot 4 also routes the auto-configured JDK `HttpClient` through them. | Keep writing `var user = repo.findById(id);`. The blocking call now costs a heap object, not an OS thread. Quarkus spells it per-method with `@RunOnVirtualThread`; Helidon 4 built its entire WebServer on them. |
| **Reactive (WebFlux / Project Reactor)** | Non-blocking pipelines over an event loop. Genuinely necessary for **backpressure**, streaming, and very high fan-out — and genuinely required if you need to express "slow this producer down." Not necessary merely to survive blocking I/O anymore. | `Flux<T>`, `Mono<T>`, `WebClient`. Choose it for stream semantics, not for thread economics. |

**The pinning caveat, and why it is mostly historical.** In JDK 21–23 a virtual thread could not unmount inside a `synchronized` block — it *pinned* its carrier, and enough pinning silently reintroduced the exact thread-starvation you adopted Loom to escape. **JEP 491 fixed this in JDK 24** by changing "the JVM's implementation of the `synchronized` keyword so that virtual threads can acquire, hold, and release monitors, independently of their carriers." Pinning now survives only in narrow cases: class loading and resolution, class initializers, and native code with callbacks. If you are on JDK 21–23, the old advice (replace hot `synchronized` with `ReentrantLock`) still applies; on 24+ it largely does not.

**The caveats that remain, on every JDK version:**
- Virtual threads are for **I/O-bound** work. They "improve throughput for I/O-bound workloads, not computational performance." A long computation still monopolizes its carrier — the scheduler cannot preempt it.
- Libraries that pool objects in `ThreadLocal` — Quarkus names **Jackson and Netty** — degrade badly. The assumption was "few threads, so cache per thread"; virtual threads are disposable and numerous, so that cache becomes an allocation storm.
- Your database connection pool is still a pool. Ten million virtual threads contending for 20 connections is a queue, not throughput.

**Synthesis:** on JDK 24+ the honest default for an I/O-bound Spring service is blocking code on virtual threads. Reach for WebFlux when you need backpressure or streaming semantics — which is a real need, just a much narrower one than the 2018 consensus assumed.

## GraalVM Native Image: the same question, answered at build time

Native Image compiles Java "ahead-of-time to a binary — a native executable" that will "start in milliseconds," "deliver peak performance immediately, with no warmup," and "use a fraction of the resources required by the Java Virtual Machine." Current GraalVM is **25.3 (Innovation)**, with **25.0 as the LTS**; Spring Boot 4.1.1 documents GraalVM Community 25 with Native Build Tools 1.1.8.

The mechanism is the **closed-world assumption**: static analysis walks the reachable graph, and everything unreachable is deleted. Because "the analysis does not run your application," anything discovered dynamically must be declared in advance. Spring AOT does that declaring for you — but the constraints land on your code regardless:

- **The classpath is fixed at build time and cannot change.** No dynamic class loading, no plugins discovered at runtime.
- **"There is no lazy class loading, everything shipped in the executables will be loaded in memory on startup."** This inverts a habit: dead weight you never call is free on the JVM and is not free here.
- **The beans defined in your application cannot change at runtime**, which constrains `@Profile` and `@ConditionalOnProperty` — the very mechanisms Spring's dynamism is built on. Your prod and staging wiring must be decided when you build, not when you deploy.
- Reflection, resources, serialization, JNI, and dynamic proxies all need hints. Yours are generated; a third-party library's may not be.

**The pattern generalises.** .NET Native AOT answers the identical problem with the identical shape of constraint and the identical partial coverage: `PublishAot`, a trimmer, mandatory `System.Text.Json` source generation because "reflection isn't supported in Native AOT" — and a compatibility table where Minimal APIs are only *partially* supported and MVC, Blazor Server, Session, OData, and non-JWT authentication are **not supported at all**. Two ecosystems, no shared code, same conclusion: you cannot have both unrestricted runtime dynamism and a statically analyzable binary. Every runtime that wants millisecond starts eventually charges the same toll.

**Practically:** build the JVM jar as your default artifact and treat native image as a per-service decision justified by a measured startup or RSS number, not as an upgrade. The build is slow, the debugging story is worse, and a library that lacks hints fails at *runtime* in the native binary while working perfectly on the JVM.

## Testcontainers

Testcontainers is the strongest thing in the JVM testing ecosystem and the reason "test against a real database" stopped being aspirational. It starts real Docker containers — Postgres, Kafka, Redis, whatever — as part of the test lifecycle, so integration tests run against the actual engine instead of an in-memory impostor that disagrees with production about transactions, types, and SQL dialect.

Spring Boot's integration is deep enough that it removes the boilerplate entirely. The key annotation is **`@ServiceConnection`**: put it on a container field and Boot creates the appropriate `ConnectionDetails` bean and overrides the connection properties itself. No `@DynamicPropertySource`, no string-building a JDBC URL.

```java
@Testcontainers
@SpringBootTest
class OrderRepositoryTests {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16");

    // No property wiring. The DataSource already points at the container.
}
```

The surrounding pieces:

- Add **`spring-boot-testcontainers`** as a test dependency. 20+ services have built-in connection factories, and one container can contribute several — Postgres yields both `JdbcConnectionDetails` and `R2dbcConnectionDetails`.
- **`@ImportTestcontainers`** pulls container declarations out of a shared interface so a fleet of test classes reuses one definition.
- **Development-time services** (via `spring-boot-devtools`) run the same containers during `bootRun`, so local development and CI share one definition of "what a database is."
- TLS is covered: `@Ssl`, `@JksKeyStore`, `@JksTrustStore`, `@PemKeyStore`, `@PemTrustStore` compose with `@ServiceConnection`.

Reuse containers across the whole suite (a `static` field, or a shared base class) rather than per test class — container startup, not your assertions, will otherwise dominate the run.

The rest of the testing surface: **`@SpringBootTest`** boots the full context (`MOCK`, `RANDOM_PORT`, `DEFINED_PORT`, `NONE`); **slice annotations** — `@WebMvcTest`, `@DataJpaTest`, `@JsonTest`, `@WebFluxTest` — boot only the relevant third of it and are dramatically faster; **`@MockitoBean`** / **`@MockitoSpyBean`** replace a bean in the context with a mock or spy; clients are `MockMvc`, the AssertJ-native `MockMvcTester`, `TestRestTemplate`, `WebTestClient`, and `RestTestClient`.

## Maven vs Gradle

There is no wrong answer here, but there is a wrong reason. Both are fully supported by Spring Boot — 4.1.1 requires **Maven 3.6.3+** or **Gradle 8.14 (for 8.x) or 9.x**.

| | Definition | Example |
|---|---|---|
| **Maven** | Declarative XML. The build is *data*, not a program: a fixed lifecycle (`validate`→`compile`→`test`→`package`→`install`→`deploy`) that plugins bind into. Verbose, rigid, and therefore **legible to anyone and to tooling** — every Maven build looks the same, which is worth more than it sounds on a team. Dependency versions come from the `spring-boot-dependencies` BOM via `<dependencyManagement>`. | `pom.xml`, `./mvnw spring-boot:run`, `./mvnw -Pnative native:compile`. |
| **Gradle** | Imperative/DSL build scripts in Kotlin or Groovy. The build is *code*: faster on large multi-module projects thanks to incremental builds and the build cache, far more flexible, and correspondingly easier to turn into a bespoke program only one person understands. Prefer the **Kotlin DSL** (`build.gradle.kts`) for IDE completion and type-checking. | `build.gradle.kts`, `./gradlew bootRun`, `io.spring.dependency-management` or Gradle's native platform support for the BOM. |

Use the **wrapper** (`mvnw` / `gradlew`, committed to the repo) in both cases — it pins the build-tool version per project so CI and every laptop run the identical build. Choose Maven by default; choose Gradle when you have a real multi-module monorepo whose build times you have actually measured.

## Temurin vs Corretto vs Zulu vs GraalVM

"Which Java do I install?" is a question with a genuinely confusing answer, because OpenJDK is a *source* project and what you download is somebody's **build** of it. The builds are TCK-certified and functionally interchangeable; what differs is who patches them, for how long, and under what licence.

| | Definition | Example |
|---|---|---|
| **Eclipse Temurin** (Adoptium) | The vendor-neutral community default, under the Eclipse Foundation. Free, no commercial relationship, no licence questions. Adoptium commits to "support LTS releases for at least four years" — currently Java 25 to at least Sep 2031, Java 21 to at least Dec 2029, Java 17 to at least Oct 2027. | `eclipse-temurin:25-jdk` — the sane default base image and the sane default local install. |
| **Amazon Corretto** | Amazon's free, "production-ready distribution of the Open Java Development Kit," "certified as compatible with the Java SE standard," which Amazon "runs internally on thousands of production services." Quarterly updates plus out-of-band urgent security fixes. Corretto 25 is an LTS distribution. | The obvious pick on AWS, and preinstalled in several Amazon Linux and Lambda runtimes. |
| **Azul Zulu** | Azul's "100% open source, certified builds of OpenJDK," free and TCK-certified, offered for Java 8, 11, 17, 21, and 25. Azul also sells **Core** (commercially supported drop-in) and **Prime** (a performance-tuned JVM with a different JIT), which are separate products — do not conflate them with free Zulu. | Common where a commercial support contract is a procurement requirement. |
| **GraalVM** | Oracle's JDK distribution with an advanced JIT **and** the `native-image` AOT compiler. Current: **25.3 (Innovation)**, with **25.0** as the LTS. You install it when you intend to build native binaries — not as a general-purpose JDK. | `native-image`, and the GraalVM Community 25 that Spring Boot 4.1.1 documents. |

**What LTS actually means.** The OpenJDK project ships a release every six months — JDK 26 went GA 2026-03-17, JDK 25 on 2025-09-16, JDK 24 on 2025-03-18. Every third or fourth is designated **LTS**: 8, 11, 17, 21, 25. That designation comes from the *distributors*, not the JDK itself, and it means they will keep backporting security fixes for years instead of six months. Non-LTS releases "receive updates for approximately six months before reaching End of Service/Support Life."

So: **run an LTS in production** (25 today, 21 if you have a reason), and note that this is a floor rather than a ceiling — Spring Boot 4.1.1's baseline is Java 17 but it is tested through Java 26, and running 25 gives you virtual threads with JEP 491's pinning fix already in.

## Gotchas & Mental Model Traps

1. **"Spring Boot is a different framework from Spring."** — It is a build-and-configuration convention over the same Spring Framework, and it introduces no new programming model. Everything you learn about `@Transactional`, AOP proxying, and the `ApplicationContext` is Framework knowledge that outlives whichever Boot version you are on. The practical payoff: when behaviour surprises you, decide *which layer owns it* before searching. Bean-exists-or-not is Boot; what-the-bean-does is Framework.
2. **"I'll add the dependency and configure it later."** — On Spring Boot, adding a dependency *is* configuration. A starter on the classpath fires auto-configurations that define beans, open ports, and change behaviour with no code from you. Adding `spring-boot-starter-security` to get one utility class locks every endpoint behind HTTP Basic with a generated password. Run with `--debug` and read the condition evaluation report — it lists every auto-configuration that matched and every one that did not, with reasons, and it is the single highest-value diagnostic in the framework.
3. **"`@Transactional` on this private/self-called method will roll back."** — It will not, silently. Spring implements it with a **proxy**: the annotation only takes effect on calls that arrive *through* the proxy from outside the bean. A `private` method, or one bean method calling another via `this.doWork()`, bypasses the proxy entirely and runs with no transaction. This is the single most common Spring bug in existence, it produces no error, and the fix is to move the method to a separate bean (or use `AopContext`, which you will regret).
4. **"Startup time is a benchmark concern."** — It is a *billing model* concern. On a long-lived VM, three seconds of boot amortized over a month is noise. On a scale-to-zero platform or per-invocation billing, it is on the critical path of a real user's request, every cold start. The framework choice is downstream of the deployment model, so decide the deployment model first — and if you are already on Spring with a cold-start problem, measure before you rewrite: Spring AOT and a native image may close the gap without changing frameworks.
5. **"We're on Java 21, so virtual threads are safe to switch on."** — On JDK 21–23 a `synchronized` block **pins** the virtual thread to its carrier, and enough pinning in a hot path reproduces the exact thread starvation you enabled Loom to avoid. JEP 491 fixed this in **JDK 24**. On 21–23, audit hot paths for `synchronized` (replace with `ReentrantLock`) before flipping the switch; on 24+, stop worrying about it.
6. **"Native image is just a faster way to package the same app."** — It is a different execution model with a closed-world contract. The classpath freezes at build time, there is no lazy class loading ("everything shipped in the executables will be loaded in memory on startup"), and your beans cannot change at runtime — which constrains `@Profile` and `@ConditionalOnProperty`, the very features you probably use to differentiate environments. Worse, a third-party library missing reflection hints works perfectly on the JVM and fails **at runtime in the native binary**, so your JVM test suite does not cover the artifact you ship. Test the native binary itself, in CI.
7. **"H2 in tests is close enough to Postgres."** — It is not, and the disagreements surface as production-only bugs: dialect differences, type coercion, `ON CONFLICT`, JSON columns, isolation-level semantics. Testcontainers with `@ServiceConnection` removes essentially all of the setup cost that made the in-memory shortcut tempting. Use a `static` container shared across the suite so startup does not dominate the run.
8. **"`@Value` everywhere is fine."** — It scatters your configuration surface across the codebase, defers every typo to the first request that touches it, and gives you nothing to validate. `@ConfigurationProperties` binds a whole subtree to one typed object, supports relaxed binding, and — combined with Jakarta Bean Validation — **fails the boot** rather than failing in production at 3am. Wrong config should be a startup crash, not a runtime surprise.
9. **"I'll pin dependency versions myself."** — Spring Boot's value is partly that `spring-boot-dependencies` curates a set of third-party versions known to work together. Overriding one to chase a CVE or a feature is legitimate but it is a deliberate act with a compatibility cost; doing it by habit reintroduces exactly the dependency-hell the BOM exists to prevent.
10. **"Reactive is how you do high performance on the JVM."** — That was true when the alternative was a few hundred pooled OS threads. Since JDK 21 it is mostly not: virtual threads give you the same I/O scaling while keeping stack traces, debuggers, profilers, and `try`/`catch`. Reactive remains correct for **backpressure and streaming** — you cannot express "slow the producer down" with blocking calls — but "we need throughput" is no longer a sufficient reason to give up the debugger.

## Common Misconceptions

1. **"Spring is slow."** — Conflates two different numbers. Spring's *startup* is heavy, by design, because it resolves the object graph at runtime by scanning and reflecting. Its *steady-state request throughput* is a JIT-compiled JVM serving requests, and it is competitive. If your workload is a long-running service, you pay the heavy cost once per deploy and it never appears in a latency percentile.
2. **"Quarkus and Micronaut are faster frameworks."** — They are faster to **start** and lighter in **RSS**, which they achieve by moving DI to compile time. That is a specific, measured, real advantage on a specific axis, and it is not a general claim about request handling. Once a JVM is warm, the framework is rarely what determines your p99 — your database is.
3. **"Spring Boot includes an application server, so it's heavyweight."** — Backwards. Spring Boot *replaced* the application server. The old model deployed a WAR into a separately administered Tomcat/JBoss; Boot embeds the server in an executable jar so `java -jar app.jar` is the entire deployment, which is exactly what made Java containerizable. Spring Boot 4.1.1 embeds Tomcat 11.0.x or Jetty 12.1.x (Servlet 6.1).
4. **"Jakarta EE is dead / Java EE and Jakarta EE are different things."** — Same lineage, different steward: Oracle transferred Java EE to the Eclipse Foundation, and with **Jakarta EE 9** the package namespace changed from `javax.*` to `jakarta.*`. That rename is the single most disruptive event in recent Java history — it is why upgrading across the Spring Boot 2→3 boundary broke every import — and it is a namespace change, not a technology change. Jakarta EE 11 is current, 12 is in development, and Spring implements its APIs (Servlet 6.1, Persistence 3.2, Validation 3.1) without being an EE server.
5. **"Spring Boot 4 is a rewrite."** — It is a baseline and modularization step: Spring Framework 7, Jakarta EE 11-era APIs, Jackson 3.0, Hibernate 7.1, Gradle 9 support, plus new capabilities like auto-configured HTTP Service Clients, API versioning (`spring.mvc.apiversion.*`), and a `spring-boot-starter-opentelemetry`. Real migration work, mostly mechanical — including starter renames such as `spring-boot-starter-web` → **`spring-boot-starter-webmvc`**.
6. **"You need Spring Cloud to build microservices."** — Spring Cloud solves problems that a *platform* usually already solves. If you run on Kubernetes, service discovery, config distribution, and routing are handled by the cluster, and adding Spring Cloud gives you a second implementation of each to keep in sync. Adopt individual pieces (Gateway, Stream) for concrete needs; do not adopt the release train as a definition of "doing microservices."
7. **"Annotations are magic and that's why Spring is hard to debug."** — Annotations are inert metadata; what makes behaviour hard to trace is that a *proxy* sits between the caller and your object. Once you internalize "Spring wrapped my bean, and only calls through the wrapper see the annotation," `@Transactional`, `@Cacheable`, `@Async`, and `@Retryable` all stop being mysterious and start failing in the same predictable way.
8. **"There's one Java, and Oracle owns it."** — OpenJDK is the open-source reference implementation, and Temurin, Corretto, Zulu, and GraalVM are all TCK-certified builds of it. They are functionally interchangeable; they differ in who patches them and for how long. The genuinely load-bearing choice is **LTS versus non-LTS** (8, 11, 17, 21, 25 are LTS; everything else gets roughly six months), not which vendor's logo is on the tarball.
9. **"Choose Gradle, it's the modern one."** — Gradle is faster on large multi-module builds and more flexible. That flexibility is also how build scripts become bespoke programs one person understands. Maven's rigidity is a feature on a team: every Maven build has the same shape, and tooling and newcomers both benefit. Pick Gradle for measured build-time pain in a real monorepo, not for modernity.
10. **"Virtual threads make everything faster."** — They make **I/O-bound** work scale; they "improve throughput for I/O-bound workloads, not computational performance," and a long computation still monopolizes its carrier because the scheduler cannot preempt it. They also degrade libraries that pool objects in `ThreadLocal` (Quarkus explicitly names Jackson and Netty), and they do nothing whatsoever about your 20-connection database pool.

## Further Reading

1. **[Spring Boot project page](https://spring.io/projects/spring-boot)** — authoritative on the current GA version (4.1.1 as of 2026-09-04) and the support timeline.
2. **[Spring Boot system requirements](https://docs.spring.io/spring-boot/system-requirements.html)** — Java 17 baseline through Java 26, Spring Framework 7.0.9+, Maven 3.6.3+, Gradle 8.14/9.x, Tomcat 11.0.x / Jetty 12.1.x, GraalVM Community 25.
3. **[Spring Boot build systems](https://docs.spring.io/spring-boot/reference/using/build-systems.html)** — the starter catalogue, the `spring-boot-dependencies` BOM, and the 4.x renames (`spring-boot-starter-web` → `spring-boot-starter-webmvc`).
4. **[Spring Boot task execution and scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)** — `spring.threads.virtual.enabled=true`, Java 21+, and the `SimpleAsyncTaskExecutor`/`SimpleAsyncTaskScheduler` swap that "will ignore any pooling related properties."
5. **[Spring Boot Testcontainers support](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html)** — `@ServiceConnection`, `@ImportTestcontainers`, the `ConnectionDetails` beans, and the SSL annotations.
6. **[Spring Boot testing](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html)** — `@SpringBootTest` web environments, the slice annotations, `@MockitoBean`/`@MockitoSpyBean`, and `MockMvcTester`.
7. **[Introducing GraalVM Native Images (Spring Boot)](https://docs.spring.io/spring-boot/reference/packaging/native-image/introducing-graalvm-native-images.html)** — what Spring AOT generates, and the constraints: fixed classpath, "no lazy class loading," beans that cannot change at runtime.
8. **[Spring MVC functional endpoints (WebMvc.fn)](https://docs.spring.io/spring-framework/reference/web/webmvc-functional.html)** — `RouterFunction`, `RouterFunctions.route()`, `.path()`/`.nest()`, and the `ServerRequest`→`ServerResponse` handler signature, for when annotations are not the shape you want.
9. **[Spring Boot 4.0 release notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes)** — Spring Framework 7, Jackson 3.0, Hibernate 7.1, HTTP Service Clients, API versioning, the OpenTelemetry starter.
10. **[Spring Cloud](https://spring.io/projects/spring-cloud)** — release train 2025.1.3 "Oakwood," aligned to Boot 4.0.x/4.1.x, and the sub-project list.
11. **[JEP 444: Virtual Threads](https://openjdk.org/jeps/444)** — delivered in JDK 21; the thread-per-request rationale and the I/O-bound-only caveat.
12. **[JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)** — delivered in JDK 24; ends `synchronized` pinning, leaves class loading, class initializers, and native callbacks.
13. **[OpenJDK JDK releases](https://openjdk.org/projects/jdk/)** — GA dates: JDK 26 on 2026-03-17, 25 on 2025-09-16, 24 on 2025-03-18, 21 on 2023-09-19.
14. **[Adoptium support roadmap](https://adoptium.net/support/)** — which versions are LTS (8, 11, 17, 21, 25), "at least four years" of LTS support, and the ~six-month life of non-LTS releases.
15. **[GraalVM Native Image reference](https://www.graalvm.org/latest/reference-manual/native-image/)** — the closed-world assumption, "the analysis does not run your application," and the metadata requirement for reflection/JNI/proxies.
16. **[Quarkus virtual threads guide](https://quarkus.io/guides/virtual-threads)** — `@RunOnVirtualThread`, and the clearest official write-up of the `ThreadLocal` pooling and carrier-monopolization caveats.
17. **[Micronaut Framework 5.0 with Java 25 baseline](https://micronaut.io/2026/04/27/micronaut-framework-5-0-with-java-25-baseline/)** — the JDK 25 baseline and the compile-time metadata direction.
18. **[Micronaut core documentation](https://docs.micronaut.io/5.1.x/core/)** — the design goals stated as "Minimal use of reflection," "Minimal use of proxies," "No runtime bytecode generation."
19. **[Helidon](https://helidon.io/)** — 4.5.0, SE vs MP, and "the world's first web server written from scratch that is fully based on virtual threads."
20. **[Dropwizard getting started](https://www.dropwizard.io/en/stable/getting-started.html)** — 5.0.x, Java 17 minimum, and the explicit list of what it bundles.
21. **[Jakarta EE Platform specifications](https://jakarta.ee/specifications/platform/)** — Jakarta EE 11 current, 12 in development, and the version history behind the `javax.*` → `jakarta.*` rename.
22. **[ASP.NET Core Native AOT](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/native-aot)** — the non-JVM parallel: the same closed-world toll, with a compatibility table showing Minimal APIs partial and MVC unsupported.
