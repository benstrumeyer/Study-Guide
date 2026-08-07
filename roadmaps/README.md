# Learning Roadmaps

> Curated prereq order over the guides in this repo. Solid boxes are the recommended path; dashed are alternatives you can pick between.

## Backend

```mermaid
flowchart TD
  internet["Internet"]
  os["OS & General Knowledge"]
  language["Learn a Language"]
  java(["Java"])
  golang(["Go"])
  csharp(["C# / .NET"])
  git["Version Control (Git)"]
  relational_db["Relational Databases"]
  postgres["PostgreSQL"]
  nosql(["NoSQL Databases"])
  db_internals["More about Databases"]
  indexes["Indexes"]
  apis["Learn about APIs"]
  rest["REST"]
  auth["Authentication"]
  caching["Caching"]
  redis["Redis"]
  web_security["Web Security"]
  testing["Testing"]
  cicd["CI / CD"]
  principles["Design & Dev Principles"]
  ddd(["Domain-Driven Design"])
  architecture["Architectural Patterns"]
  microservices(["Microservices"])
  message_brokers["Message Brokers"]
  containers["Containerization"]
  kubernetes(["Kubernetes"])
  graphql(["GraphQL"])
  websockets["WebSockets"]
  scale["Building for Scale"]
  reliability["Reliability (SRE)"]
  internet --> os
  os --> language
  language --> java
  language --> golang
  language --> csharp
  language --> git
  git --> relational_db
  relational_db --> postgres
  relational_db --> nosql
  relational_db --> db_internals
  db_internals --> indexes
  git --> apis
  apis --> rest
  apis --> auth
  apis --> caching
  caching --> redis
  apis --> web_security
  caching --> testing
  testing --> cicd
  testing --> principles
  principles --> ddd
  principles --> architecture
  architecture --> microservices
  architecture --> message_brokers
  architecture --> containers
  containers --> kubernetes
  apis --> graphql
  containers --> websockets
  containers --> scale
  scale --> reliability
  classDef alt stroke-dasharray: 5 5
  class java,golang,csharp,nosql,ddd,microservices,kubernetes,graphql alt
```

| Step | Guide |
|---|---|
| Internet | [How the web works](../how-the-web-works/) |
| OS & General Knowledge | [Operating systems](../operating-systems/) |
| Learn a Language | [Python](../python/) |
| Java *(alt)* | [Java](../java/) |
| Go *(alt)* | [Go](../golang/) |
| C# / .NET *(alt)* | [C# / .NET](../csharp-dotnet/) |
| Version Control (Git) | [Git](../git/) |
| Relational Databases | [Relational databases](../relational-databases/) |
| PostgreSQL | [PostgreSQL](../postgresql/) |
| NoSQL Databases *(alt)* | [NoSQL stores](../nosql-stores/) |
| More about Databases | [Database internals](../database-internals/) |
| Indexes | [Indexes](../indexes/) |
| Learn about APIs | [API design](../api-design/) |
| REST | [REST](../rest/) |
| Authentication | [Web auth](../web-auth/) |
| Caching | [Caching](../caching/) |
| Redis | [Redis](../redis/) |
| Web Security | [OWASP Top 10](../owasp-top-10/) |
| Testing | [Testing strategy](../testing-strategy/) |
| CI / CD | [CI/CD pipelines](../cicd-pipelines/) |
| Design & Dev Principles | [SWE fundamentals (SOLID, DRY)](../software-engineering-fundamentals/) |
| Domain-Driven Design *(alt)* | [Domain-driven design](../domain-driven-design/) |
| Architectural Patterns | [Backend architecture patterns](../backend-architecture-patterns/) |
| Microservices *(alt)* | [Microservices](../microservices/) |
| Message Brokers | [Message queues](../message-queues/) |
| Containerization | [Docker](../docker/) |
| Kubernetes *(alt)* | [Kubernetes](../kubernetes/) |
| GraphQL *(alt)* | [GraphQL / beyond REST](../api-design-beyond-rest/) |
| WebSockets | [WebSockets](../websockets/) |
| Building for Scale | [Distributed systems](../distributed-systems/) |
| Reliability (SRE) | [SRE](../sre-reliability-engineering/) |

## Frontend

```mermaid
flowchart TD
  internet["Internet"]
  html["HTML"]
  css["CSS"]
  javascript["JavaScript"]
  git["Version Control (Git)"]
  package_managers["Package Managers"]
  accessibility["Accessibility"]
  build_tools["Build Tools"]
  webpack["Webpack"]
  vite["Vite"]
  babel(["Babel"])
  framework["Pick a Framework"]
  react["React.js"]
  vue(["Vue.js"])
  typescript["TypeScript"]
  web_components["Web Components"]
  testing["Testing"]
  jest["Jest"]
  testing_library["Testing Library"]
  playwright["Playwright"]
  pwa["PWA & Web APIs"]
  web_workers["Web Workers"]
  performance["Performance"]
  ssr["Server-Side Rendering"]
  micro_frontends["Micro-frontends"]
  desktop["Desktop Apps"]
  mobile["Mobile Apps"]
  internet --> html
  html --> css
  html --> javascript
  javascript --> git
  git --> package_managers
  css --> accessibility
  package_managers --> build_tools
  build_tools --> webpack
  build_tools --> vite
  build_tools --> babel
  build_tools --> framework
  framework --> react
  framework --> vue
  framework --> typescript
  framework --> web_components
  typescript --> testing
  testing --> jest
  testing --> testing_library
  testing --> playwright
  testing --> pwa
  pwa --> web_workers
  pwa --> performance
  pwa --> ssr
  ssr --> micro_frontends
  framework --> desktop
  ssr --> mobile
  classDef alt stroke-dasharray: 5 5
  class babel,vue alt
```

| Step | Guide |
|---|---|
| Internet | [How the web works](../how-the-web-works/) |
| HTML | [Frontend fundamentals](../frontend-fundamentals/) |
| CSS | [CSS](../css/) |
| JavaScript | [JavaScript](../javascript/) |
| Version Control (Git) | [Git](../git/) |
| Package Managers | [pnpm / npm](../pnpm/) |
| Accessibility | [Accessibility](../accessibility/) |
| Build Tools | [Frontend build tooling](../frontend-build-tooling/) |
| Webpack | [Webpack](../webpack/) |
| Vite | [Vite](../vite/) |
| Babel *(alt)* | [Babel](../babel/) |
| Pick a Framework | [React](../react/) |
| React.js | [React](../react/) |
| Vue.js *(alt)* | [Vue](../vue/) |
| TypeScript | [TypeScript](../typescript/) |
| Web Components | [Shadow DOM](../shadow-dom/) |
| Testing | [Testing strategy](../testing-strategy/) |
| Jest | [Jest](../jest/) |
| Testing Library | [Testing Library](../testing-library/) |
| Playwright | [Playwright](../playwright/) |
| PWA & Web APIs | [Web platform APIs](../web-platform-apis/) |
| Web Workers | [Web Workers](../web-workers/) |
| Performance | [Browser performance](../browser-performance/) |
| Server-Side Rendering | [Next.js (SSR)](../nextjs/) |
| Micro-frontends | [Micro-frontends](../micro-frontends/) |
| Desktop Apps | [Electron](../electron/) |
| Mobile Apps | [React Native](../react-native/) |

## System Design

```mermaid
flowchart TD
  networking["Networking"]
  http["HTTP & APIs"]
  caching["Caching"]
  load_balancing["Load Balancing"]
  grpc(["gRPC"])
  circuit_breakers["Circuit Breakers"]
  networking --> http
  http --> caching
  networking --> load_balancing
  http --> grpc
  caching --> circuit_breakers
  classDef alt stroke-dasharray: 5 5
  class grpc alt
```

| Step | Guide |
|---|---|
| Networking | [Networking foundations](../networking/) · [Networking concepts](../networking/) |
| HTTP & APIs | [API design](../api-design/) |
| Caching | [Caching foundations](../caching/) · [Caching concepts](../caching/) |
| Load Balancing | [Backend architecture patterns](../backend-architecture-patterns/) |
| gRPC *(alt)* | [API design beyond REST (gRPC)](../api-design-beyond-rest/) |
| Circuit Breakers | [Resilience & failure handling](../resilience-failure-handling/) |

