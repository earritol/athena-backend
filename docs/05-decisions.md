# Athena Architecture Decisions

## Introduction

This document records the major architectural decisions made during the development of Athena.

Each decision includes its motivation, alternatives considered, and expected impact.

---

# ADR-001

## Decision

Use a Modular Monolith architecture.

### Status

Accepted

### Context

Athena is currently developed and maintained by a single developer.

Although the platform is expected to grow, the current complexity does not justify a distributed architecture.

### Alternatives

- Microservices
- Service-Oriented Architecture
- Modular Monolith

### Decision

Adopt a Modular Monolith with clear domain boundaries.

### Consequences

Advantages

- Easier development
- Simpler deployments
- Better debugging
- Lower infrastructure cost

Trade-offs

- Requires discipline to maintain module boundaries.

---

# ADR-002

## Decision

Adopt Hexagonal Architecture.

### Status

Accepted

### Context

Athena integrates with multiple external providers.

Business rules should remain independent from infrastructure.

### Alternatives

- MVC
- Layered Architecture
- Clean Architecture
- Hexagonal Architecture

### Decision

Adopt Hexagonal Architecture.

### Consequences

Advantages

- Easy provider replacement
- Better testing
- Strong separation of concerns

---

# ADR-003

## Decision

Use PostgreSQL as the primary database.

### Status

Accepted

### Context

Athena requires transactional consistency and relational data.

### Alternatives

- MySQL
- MariaDB
- MongoDB
- PostgreSQL

### Decision

PostgreSQL

### Consequences

- ACID compliance
- Excellent indexing
- JSON support
- Mature ecosystem

---

# ADR-004

## Decision

Use Redis for caching.

### Status

Accepted

### Context

Market data changes frequently and should not always hit the database.

### Alternatives

- In-memory cache
- Memcached
- Redis

### Decision

Redis

### Consequences

- Lower latency
- Reduced database load
- Shared cache across services

---

# ADR-005

## Decision

Use Drizzle ORM.

### Status

Accepted

### Context

The project requires strong TypeScript support and SQL transparency.

### Alternatives

- Prisma
- TypeORM
- Sequelize
- Drizzle

### Decision

Drizzle ORM

### Consequences

- Type-safe SQL
- Better control over queries
- Lightweight runtime

---

# ADR-006

## Decision

Deploy using Docker Compose.

### Status

Accepted

### Context

Athena currently runs on a single Oracle Cloud VM.

### Alternatives

- Kubernetes
- ECS
- Docker Compose

### Decision

Docker Compose

### Consequences

- Simple deployments
- Low operational overhead
- Easy maintenance

---

# ADR-007

## Decision

Use Oracle Cloud Always Free for the MVP.

### Status

Accepted

### Context

The MVP prioritizes low operational cost while validating the platform.

### Alternatives

- AWS
- Azure
- DigitalOcean
- Oracle Cloud

### Decision

Oracle Cloud

### Consequences

- Zero infrastructure cost for the MVP
- ARM-based environment
- Limited resources that encourage optimization

---

# ADR-008

## Decision

Document the platform before generating code.

### Status

Accepted

### Context

The project uses AI-assisted development.

Providing structured documentation improves consistency and reduces technical debt.

### Decision

Complete the architecture documentation before generating implementation tasks.

### Consequences

- Better AI-generated code
- Clear project direction
- Easier onboarding
- Reduced refactoring
