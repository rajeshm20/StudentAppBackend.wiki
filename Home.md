<div align="center">

![StudentAppBackend Banner](https://raw.githubusercontent.com/rajeshm20/StudentAppBackend/main/docs/images/vapor-swift-banner.png)

# StudentAppBackend Engineering Wiki

**High-performance, production-grade Vapor 4 / Swift 6 backend powering student identity, dual REST & GraphQL APIs, and academic management.**

</div>

---

## Welcome to the Documentation Hub

Welcome to the official developer documentation and technical architecture wiki for **StudentAppBackend**. This wiki details the engineering architecture, step-by-step implementation of all platform features, production cutover procedures, and strategic roadmap milestones.

Whether you are developing new client experiences (e.g., the iOS `StudyApp`), auditing security policies, or managing database migrations, this repository serves as your authoritative technical reference.

---

## Architecture at a Glance

StudentAppBackend is architected as an asynchronous, layered, domain-driven service designed for cloud deployment:

```mermaid
graph LR
    Client[Clients: iOS / Web / API] --> Gateway[Security & Middleware Layer]
    Gateway --> Dispatcher{Route Dispatcher}
    Dispatcher -->|REST /auth & /students| RESTControllers[REST Route Controllers]
    Dispatcher -->|GraphQL /graphql| GraphQLResolvers[Graphiti GraphQL Resolvers]
    RESTControllers --> Services[Domain Services: Auth, Token, Student]
    GraphQLResolvers --> Services
    Services --> Fluent[Fluent ORM / SQLKit]
    Fluent --> Postgres[(PostgreSQL 16 Engine)]
    Services -.-> SendGrid[SendGrid Email API]
```

---

## Documentation Index

| Section | Description |
| :--- | :--- |
| **[Architecture & Design](Architecture-and-Design)** | Architectural layers, concurrency model, security middleware pipeline, and data domain models. |
| **[Authentication & RBAC Guide](Authentication-and-RBAC-Guide)** | Step-by-step implementation of canonical student signup, JWT issuance, real-time revocation, OTP recovery, and RBAC authorization. |
| **[GraphQL Integration Guide](GraphQL-Integration-Guide)** | Schema definition, Graphiti type modeling, query/mutation resolvers, authorization parity, and GraphiQL playground. |
| **[Database Migration & PostgreSQL Cutover](Database-Migration-and-PostgreSQL-Cutover)** | Full post-mortem and step-by-step runbook for the migration from MySQL to PostgreSQL 16 (`v2.0.0`). |
| **[Deployment & Operations](Deployment-and-Operations)** | Production multi-stage Docker build, GHCR automated workflows, standalone Linux binary compilation, and health probes. |
| **[Roadmap & Future Plans](Roadmap-and-Future-Plans)** | Phased implementation milestones, active workstreams, and future domain additions (Classrooms, Attendance, APNs). |
| **[Legacy MySQL Setup](Mysql-setup-for-vapor-server)** | Historical reference for running older development environments prior to the PostgreSQL 16 migration (`v1.0.0-mysql`). |

---

## Key Platform Invariants

1. **Strict Concurrency**: Fully compliant with Swift 6 strict concurrency checks (`@preconcurrency`, `Sendable`, non-blocking event loops).
2. **Dual-Protocol Parity**: Every capability exposed over REST has exact parity in GraphQL with identical authorization rules.
3. **Defense-in-Depth**:
   - Zero hardcoded secrets; fail-loudly validation on boot.
   - Enforced minimum TLS 1.2 with PFS and AEAD ciphers.
   - Strict IDOR (Insecure Direct Object Reference) prevention.
   - Immediate JWT revocation on logout via persistent blacklist table.
4. **Resilient Data Persistence**: Backed by PostgreSQL 16 with sequence isolation, type safety, and transactional consistency.
