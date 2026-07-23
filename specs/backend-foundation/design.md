# Backend Foundation — Technical Design

## Document Information

| Field | Value |
|-------|-------|
| Module | Backend Foundation |
| Project | Athena |
| Version | 2.0 |
| Status | Draft |
| Owner | Athena Development Team |
| Last Updated | July 2026 |

---

# 1. Architecture Overview

## Design Philosophy

The Backend Foundation establishes the technical substrate upon which every Athena business module operates. It owns no trading logic. Its single purpose is to provide a secure, observable, and extensible platform that future modules consume without modification.

The design follows Hexagonal Architecture within a Modular Monolith, ensuring that:

- Business logic is completely decoupled from infrastructure.
- External dependencies are accessed exclusively through abstract port interfaces.
- Any adapter can be replaced without impacting the rest of the system.
- The platform is testable at every layer in isolation.

## Architectural Constraints

| Constraint | Rationale | Reference |
|------------|-----------|-----------|
| Modular Monolith | Single developer, single deployment target, low complexity | ADR-001 |
| Hexagonal Architecture | Multiple external providers, testability, adapter replacement | ADR-002 |
| PostgreSQL persistence | Transactional consistency, relational model | ADR-003 |
| Redis caching | Low-latency market data access, reduced DB load | ADR-004 |
| Drizzle ORM | Type-safe SQL, lightweight runtime, query transparency | ADR-005 |
| Docker Compose deployment | Single VM, low operational overhead | ADR-006 |

## Technology Selection

| Concern | Technology | Selection Criteria |
|---------|-----------|-------------------|
| Language | TypeScript (strict) | Type safety, ecosystem, single language for full-stack |
| Runtime | Node.js 20+ | Non-blocking I/O, ARM support for Oracle Cloud |
| Framework | NestJS | Mature DI container, guards/pipes/interceptors pipeline, modular |
| ORM | Drizzle ORM | SQL transparency, type-safe, lightweight (ADR-005) |
| Database | PostgreSQL 15+ | ACID, JSON support, proven reliability (ADR-003) |
| Cache | Redis 7+ (ioredis client) | Sub-millisecond reads, pub/sub for future events (ADR-004) |
| Authentication | JWT (asymmetric-ready) | Stateless, scalable, standard |
| Hashing | bcrypt | Industry standard, configurable cost factor |
| Validation | class-validator | Declarative, composable, framework-integrated |
| Logging | Pino | Fastest structured JSON logger for Node.js |
| API Documentation | OpenAPI 3.0 | Interactive, auto-generated, industry standard |
| Testing | Jest + Supertest | Unit + E2E, wide community support |
| Containers | Docker + Docker Compose | Reproducible environments, simple orchestration |

---

# 2. Module Responsibilities

The Backend Foundation is a horizontal platform layer consumed by all vertical business modules.

| Responsibility | Description | Consumers |
|----------------|-------------|-----------|
| Application Bootstrap | Initialize process, validate configuration, establish connections, register middleware | All modules |
| Configuration Management | Load, validate, freeze environment-based settings | All modules |
| Authentication | Verify identity, issue/validate tokens | All protected endpoints |
| Authorization Foundation | Guards, decorators, user-context propagation | All business modules |
| Health Monitoring | Report liveness/readiness of platform and dependencies | Operations, load balancers |
| Request Validation | Validate shape, type, and constraints of incoming payloads | All controllers |
| Error Handling | Normalize exceptions into consistent API responses | All modules |
| Structured Logging | Produce correlated JSON logs for every operation | All modules |
| Persistence Foundation | Database connectivity, connection pooling, schema management | All modules requiring storage |
| Cache Foundation | Distributed cache connectivity and access patterns | All modules requiring caching |
| API Documentation | Auto-generated interactive OpenAPI specification | External clients, QA |

## Explicit Non-Responsibilities

The Backend Foundation does NOT:

- Contain any football, market, or trading logic.
- Define business-specific domain events.
- Implement external provider integrations (Matchbook, APWin).
- Manage positions, strategies, or risk.
- Provide dashboard or notification features.

---

# 3. Hexagonal Architecture Layers

## Layer Diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          EXTERNAL CLIENTS                                 │
│              (Dashboard · CLI · Mobile · Automation Scripts)              │
└──────────────────────────────────┬───────────────────────────────────────┘
                                   │ HTTP / REST
┌──────────────────────────────────▼───────────────────────────────────────┐
│                          DRIVING ADAPTERS                                 │
│                                                                          │
│   ┌─────────────┐  ┌─────────────┐  ┌────────────────┐  ┌───────────┐  │
│   │    Auth     │  │   Health    │  │      API       │  │  Global   │  │
│   │ Controller  │  │ Controller  │  │ Documentation  │  │  Guards   │  │
│   └──────┬──────┘  └──────┬──────┘  └────────────────┘  └───────────┘  │
└──────────┼─────────────────┼────────────────────────────────────────────┘
           │                 │
┌──────────▼─────────────────▼────────────────────────────────────────────┐
│                       APPLICATION LAYER                                   │
│                                                                          │
│   ┌─────────────┐  ┌─────────────┐  ┌────────────────────────────────┐  │
│   │    Auth     │  │   Health    │  │      Configuration             │  │
│   │   Service   │  │   Service   │  │        Service                 │  │
│   └──────┬──────┘  └──────┬──────┘  └────────────────────────────────┘  │
└──────────┼─────────────────┼────────────────────────────────────────────┘
           │                 │
┌──────────▼─────────────────▼────────────────────────────────────────────┐
│                        DOMAIN LAYER                                       │
│                                                                          │
│   ┌─────────────┐  ┌─────────────┐  ┌────────────────────────────────┐  │
│   │    User     │  │   Token     │  │      Port Interfaces           │  │
│   │   Entity    │  │ Value Obj.  │  │  (Repository, Token, Hash)     │  │
│   └─────────────┘  └─────────────┘  └────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
           │                 │
┌──────────▼─────────────────▼────────────────────────────────────────────┐
│                       DRIVEN ADAPTERS                                     │
│                                                                          │
│   ┌─────────────┐  ┌─────────────┐  ┌────────────────────────────────┐  │
│   │ PostgreSQL  │  │    Redis    │  │     Cryptographic Hashing      │  │
│   │  Adapter    │  │   Adapter   │  │         Adapter                │  │
│   └─────────────┘  └─────────────┘  └────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
```

## Layer Rules

| Layer | Allowed Dependencies | Forbidden Dependencies |
|-------|---------------------|----------------------|
| Domain | None (pure TypeScript) | Framework, ORM, cache client, crypto libraries |
| Application | Domain layer only | Infrastructure, adapters, external libraries |
| Infrastructure (Driven) | Domain layer (implements ports) | Application services |
| Infrastructure (Driving) | Application layer | Domain internals, other adapters |

## Dependency Flow

```
Driving Adapters → Application Services → Domain Entities + Ports
                                                     ↑
                                          Driven Adapters (implement)
```

The key invariant: dependencies always point inward. Outer layers depend on inner layers, never the reverse.

---

# 4. Package Structure

```
src/
├── main.ts                          # Entry point and bootstrap
├── app.module.ts                    # Root module composition
│
├── modules/
│   ├── auth/
│   │   ├── domain/
│   │   │   ├── entities/            # User entity
│   │   │   ├── value-objects/       # Email, Password, TokenPair
│   │   │   └── ports/              # UserRepository, TokenService, HashService
│   │   ├── application/
│   │   │   ├── commands/            # Login, RefreshToken
│   │   │   ├── services/           # Auth orchestration
│   │   │   └── dto/                # Input/Output shapes
│   │   ├── infrastructure/
│   │   │   ├── adapters/           # Port implementations (DB, JWT, Hashing)
│   │   │   ├── guards/            # Route protection
│   │   │   ├── strategies/        # Token extraction strategy
│   │   │   └── decorators/        # CurrentUser, Public
│   │   └── auth.module.ts
│   │
│   └── health/
│       ├── application/
│       │   └── services/           # Health check orchestration
│       ├── infrastructure/
│       │   └── controllers/        # HTTP endpoints
│       └── health.module.ts
│
├── common/
│   ├── config/                     # Typed config schemas + validation
│   ├── database/                   # Connection pool, schema, migrations
│   ├── cache/                      # Redis connection + cache service
│   ├── logger/                     # Structured logging + correlation
│   ├── exceptions/                 # Exception hierarchy + global filter
│   ├── interceptors/               # Correlation ID, request logging
│   ├── pipes/                      # Global validation
│   └── decorators/                 # Shared decorators
│
├── shared/
│   └── kernel/
│       ├── base.entity             # Abstract base (id, timestamps)
│       ├── result                  # Result<T, E> for error handling
│       └── domain-event            # Event interface
│
└── test/
    ├── e2e/                        # Full request lifecycle tests
    └── utils/                      # Test helpers (DB, factories)
```

## Structural Conventions

- Each module follows `domain/ → application/ → infrastructure/` layering.
- File names use kebab-case with type suffix: `{name}.{type}.ts`.
- Ports are TypeScript interfaces, never abstract classes.
- One module per business capability; one file per concept.

---

# 5. Module Dependency Graph

```
┌────────────────────────────────────────────────────────────────────┐
│                         app.module (root)                           │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                   COMMON (Global Modules)                     │  │
│  │                                                              │  │
│  │   ConfigModule ──▶ DatabaseModule ──▶ CacheModule            │  │
│  │        │                                                     │  │
│  │        └──────────▶ LoggerModule                             │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                              │                                     │
│                  ┌───────────┴───────────┐                         │
│                  │                       │                         │
│          ┌───────▼──────┐       ┌────────▼─────┐                  │
│          │  AuthModule   │       │ HealthModule │                  │
│          │              │       │              │                  │
│          │ Uses:        │       │ Uses:        │                  │
│          │  - Database  │       │  - Database  │                  │
│          │  - Cache     │       │  - Cache     │                  │
│          │  - Logger    │       │  - Logger    │                  │
│          │  - Config    │       │  - Config    │                  │
│          └──────────────┘       └──────────────┘                  │
└────────────────────────────────────────────────────────────────────┘
```

## Dependency Rules

| Module | Depends On | Depended By |
|--------|-----------|-------------|
| ConfigModule | Environment variables (external) | All modules |
| DatabaseModule | ConfigModule | AuthModule, HealthModule, future business modules |
| CacheModule | ConfigModule | HealthModule, future business modules |
| LoggerModule | ConfigModule | All modules |
| AuthModule | ConfigModule, DatabaseModule, LoggerModule | All protected modules (via guards) |
| HealthModule | ConfigModule, DatabaseModule, CacheModule, LoggerModule | External clients, load balancers |

## Global vs Feature Modules

| Type | Scope | Examples |
|------|-------|---------|
| Global | Registered once, available everywhere without import | Config, Database, Cache, Logger |
| Feature | Imported explicitly by modules that need them | Auth, Health |

---

# 6. Ports and Adapters

## Port Design Principles

- Ports express domain-meaningful operations, not technology-specific queries.
- Port method names use ubiquitous language (e.g., `findByEmail`, not `SELECT ... WHERE`).
- Ports return domain entities or value objects, never raw database rows.
- Port interfaces live inside the domain layer of the module that owns them.

## Driven Ports (Outgoing — Domain Requires)

| Port | Responsibility | Contract |
|------|---------------|----------|
| UserRepositoryPort | Persist and retrieve user aggregates | `findByEmail(email) → User?`, `findById(id) → User?`, `save(user) → User` |
| TokenServicePort | Generate and validate authentication tokens | `generateAccessToken(payload) → token`, `generateRefreshToken(payload) → token`, `verifyAccessToken(token) → payload`, `verifyRefreshToken(token) → payload` |
| HashServicePort | One-way hash and comparison of credentials | `hash(plain) → hashed`, `compare(plain, hashed) → boolean` |

## Driving Ports (Incoming — Domain Exposes)

| Port | Responsibility | Contract |
|------|---------------|----------|
| Authentication Use Cases | Login, token refresh | `login(credentials) → TokenPair`, `refresh(refreshToken) → TokenPair` |
| Health Use Cases | Platform status | `checkHealth() → HealthReport` |

## Adapter Mapping

| Port | Adapter | Technology | Replaceability |
|------|---------|-----------|----------------|
| UserRepositoryPort | PostgreSQL Repository | Drizzle ORM | Any SQL/NoSQL store implementing the port |
| TokenServicePort | JWT Token Adapter | @nestjs/jwt | Any token format (opaque, PASETO, etc.) |
| HashServicePort | Bcrypt Adapter | bcrypt | Any KDF (argon2, scrypt, etc.) |

## Adapter Selection Rationale

| Adapter Choice | Why | Alternative Path |
|---------------|-----|-----------------|
| Drizzle for persistence | Type-safe SQL, lightweight, transparent queries (ADR-005) | Swap to Prisma or raw pg if needed |
| JWT for tokens | Stateless, standard, no server-side session storage needed | Migrate to opaque tokens + Redis sessions for revocation |
| Bcrypt for hashing | Proven, configurable cost, widely audited | Upgrade to argon2id for better memory-hardness |

---

# 7. Request Lifecycle

## Pipeline Stages

Every HTTP request passes through the following stages in order:

```
 ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌──────────┐    ┌────────────┐    ┌──────────┐    ┌──────────┐
 │Correlate │───▶│  Log    │───▶│  Auth   │───▶│ Validate │───▶│ Controller │───▶│ Service  │───▶│ Adapter  │
 │   ID     │    │ Start   │    │  Guard  │    │  Pipe    │    │ (Driving)  │    │ (AppSvc) │    │ (Driven) │
 └─────────┘    └─────────┘    └─────────┘    └──────────┘    └────────────┘    └──────────┘    └──────────┘
      │                                                                                               │
      │◀──────────────────────────────────────── Response ───────────────────────────────────────────│
      │
 ┌─────────┐
 │ Log End │
 └─────────┘
```

## Stage Responsibilities

| Stage | Responsibility | Failure Behavior |
|-------|---------------|-----------------|
| Correlation ID | Assign or propagate `X-Correlation-Id` header; store in async context | Never fails |
| Logging (start) | Record method, path, timestamp, user-agent | Never fails |
| Authentication Guard | Verify JWT; extract user context; skip for public routes | Returns 401 |
| Validation Pipe | Validate request body/query/params against DTO schema | Returns 400 with field details |
| Controller | Deserialize input, delegate to application service, serialize output | Propagates exceptions |
| Application Service | Orchestrate use case, invoke ports | Throws domain/application exceptions |
| Driven Adapter | Execute infrastructure operation (DB, cache, external) | Throws infrastructure exceptions |
| Logging (end) | Record status code, duration, correlation ID | Never fails |

## Error Interception

Any exception thrown at any stage is caught by the global exception filter, which:

1. Classifies the exception type (domain, infrastructure, validation, unknown).
2. Maps to the appropriate HTTP status code.
3. Constructs a standardized error response body.
4. Logs the error with full context and correlation ID.
5. Returns the response to the client.

---

# 8. Authentication Design

## Token Architecture

Athena uses a dual-token strategy:

| Token | Purpose | Lifetime | Signing Secret | Client Storage |
|-------|---------|----------|---------------|----------------|
| Access Token | Authorize individual API requests | Short (configurable, default 15 min) | Dedicated secret | In-memory only |
| Refresh Token | Obtain new token pairs without re-authentication | Long (configurable, default 7 days) | Separate dedicated secret | Secure persistent storage |

**Design Decisions:**

- Separate signing secrets prevent compromise of one token type from affecting the other.
- Short access token lifetime limits the window of exposure if intercepted.
- Refresh tokens include a type discriminator to prevent misuse as access tokens.
- Token lifetimes are configurable via environment, not hardcoded.

## Token Payloads

**Access Token:**

| Claim | Value | Purpose |
|-------|-------|---------|
| `sub` | User ID (UUID) | Identify the authenticated user |
| `email` | User email | Convenience claim for display |
| `iat` | Issue timestamp | Track when issued |
| `exp` | Expiration timestamp | Enforce lifetime |

**Refresh Token:**

| Claim | Value | Purpose |
|-------|-------|---------|
| `sub` | User ID (UUID) | Identify the user |
| `type` | `"refresh"` | Discriminator — prevents use as access token |
| `iat` | Issue timestamp | Track when issued |
| `exp` | Expiration timestamp | Enforce lifetime |

## Login Sequence

```
 Client              Controller         Auth Service       User Repo      Hash Port       Token Port
   │                     │                   │                │               │               │
   │ POST /auth/login    │                   │                │               │               │
   │ {email, password}   │                   │                │               │               │
   │────────────────────▶│                   │                │               │               │
   │                     │  login(creds)     │                │               │               │
   │                     │──────────────────▶│                │               │               │
   │                     │                   │ findByEmail()  │               │               │
   │                     │                   │───────────────▶│               │               │
   │                     │                   │    User|null   │               │               │
   │                     │                   │◀───────────────│               │               │
   │                     │                   │                │               │               │
   │                     │                   │  [User not found → InvalidCredentials]         │
   │                     │                   │                │               │               │
   │                     │                   │ compare(plain, hash)           │               │
   │                     │                   │──────────────────────────────▶│               │
   │                     │                   │           boolean             │               │
   │                     │                   │◀──────────────────────────────│               │
   │                     │                   │                │               │               │
   │                     │                   │  [Mismatch → InvalidCredentials]              │
   │                     │                   │                │               │               │
   │                     │                   │ generateAccessToken(payload)   │               │
   │                     │                   │──────────────────────────────────────────────▶│
   │                     │                   │ generateRefreshToken(payload)  │               │
   │                     │                   │──────────────────────────────────────────────▶│
   │                     │                   │            TokenPair           │               │
   │                     │                   │◀──────────────────────────────────────────────│
   │                     │   TokenPair       │                │               │               │
   │                     │◀──────────────────│                │               │               │
   │  200 OK             │                   │                │               │               │
   │  {accessToken,      │                   │                │               │               │
   │   refreshToken}     │                   │                │               │               │
   │◀────────────────────│                   │                │               │               │
```

## Token Refresh Sequence

```
 Client              Controller         Auth Service       Token Port
   │                     │                   │                │
   │ POST /auth/refresh  │                   │                │
   │ {refreshToken}      │                   │                │
   │────────────────────▶│                   │                │
   │                     │ refresh(token)    │                │
   │                     │──────────────────▶│                │
   │                     │                   │ verifyRefresh() │
   │                     │                   │───────────────▶│
   │                     │                   │   payload      │
   │                     │                   │◀───────────────│
   │                     │                   │                │
   │                     │                   │  [Invalid/Expired → TokenExpired]
   │                     │                   │                │
   │                     │                   │ generateAccess()│
   │                     │                   │───────────────▶│
   │                     │                   │ generateRefresh()
   │                     │                   │───────────────▶│
   │                     │                   │   TokenPair    │
   │                     │                   │◀───────────────│
   │                     │   TokenPair       │                │
   │                     │◀──────────────────│                │
   │  200 OK             │                   │                │
   │  {accessToken,      │                   │                │
   │   refreshToken}     │                   │                │
   │◀────────────────────│                   │                │
```

## Protected Route Access Sequence

```
 Client              Guard              Token Port          Controller       Service
   │                   │                    │                   │               │
   │ GET /resource     │                    │                   │               │
   │ Authorization:    │                    │                   │               │
   │ Bearer <token>    │                    │                   │               │
   │──────────────────▶│                    │                   │               │
   │                   │ verifyAccess(token) │                   │               │
   │                   │───────────────────▶│                   │               │
   │                   │    payload         │                   │               │
   │                   │◀───────────────────│                   │               │
   │                   │                    │                   │               │
   │                   │  [Attach user context to request]      │               │
   │                   │────────────────────────────────────────▶               │
   │                   │                    │                   │ execute(user) │
   │                   │                    │                   │──────────────▶│
   │                   │                    │                   │    result     │
   │                   │                    │                   │◀──────────────│
   │  200 OK {data}    │                    │                   │               │
   │◀──────────────────────────────────────────────────────────│               │
```

## Route Protection Strategy

- **Default**: All routes are protected (require valid access token).
- **Opt-out**: Routes explicitly marked as public bypass authentication.
- **User Context**: Every protected request carries the authenticated user's identity, accessible to controllers and services without parameter drilling.

---

# 9. Dependency Injection Strategy

## Design Approach

Port interfaces are bound to adapter implementations through the framework's IoC container using symbolic tokens. This achieves:

- **Compile-time safety**: Type mismatches between port and adapter are caught at build time.
- **Runtime swappability**: Adapters can be changed in module configuration without touching consumers.
- **Test isolation**: Unit tests inject in-memory or mock adapters without infrastructure.

## Binding Model

```
┌──────────────────────────────────────────────────────────────┐
│                     Module Registration                        │
│                                                              │
│   Symbol Token ──────────▶ Adapter Class                     │
│                                                              │
│   USER_REPOSITORY ───────▶ PostgreSQL User Repository        │
│   TOKEN_SERVICE ─────────▶ JWT Token Adapter                 │
│   HASH_SERVICE ──────────▶ Bcrypt Hash Adapter               │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│                  Application Service                          │
│                                                              │
│   Injects: UserRepositoryPort (via USER_REPOSITORY symbol)   │
│   Injects: TokenServicePort   (via TOKEN_SERVICE symbol)     │
│   Injects: HashServicePort    (via HASH_SERVICE symbol)      │
│                                                              │
│   → Knows ONLY the port interface, never the adapter.        │
└──────────────────────────────────────────────────────────────┘
```

## Token Convention

- Each port has a corresponding Symbol token.
- Token names match the port interface name: `Symbol('PortInterfaceName')`.
- Tokens are defined in a dedicated file within the module, co-located with the port.

## Benefits for Future Modules

Any new module follows the same pattern:

1. Define a port interface in `domain/ports/`.
2. Create a Symbol token.
3. Implement the adapter in `infrastructure/adapters/`.
4. Bind token → adapter in the module definition.
5. Inject the port interface in application services.

This ensures architectural consistency across the entire platform.

---

# 10. Persistence Design

## Architecture

```
┌─────────────────────────────────────────────┐
│              Application Layer               │
│                                             │
│   Uses: Repository Ports (interfaces)       │
└──────────────────────┬──────────────────────┘
                       │
┌──────────────────────▼──────────────────────┐
│           Repository Adapter                 │
│                                             │
│   Implements: Repository Port               │
│   Uses: Connection Pool (injected)          │
│   Maps: DB rows ↔ Domain entities           │
└──────────────────────┬──────────────────────┘
                       │
┌──────────────────────▼──────────────────────┐
│         Connection Pool (Global)             │
│                                             │
│   Established at startup                    │
│   Shared across all modules                 │
│   Configured via DatabaseConfig             │
└──────────────────────┬──────────────────────┘
                       │
                       ▼
              ┌────────────────┐
              │   PostgreSQL   │
              └────────────────┘
```

## Connection Management

- A single connection pool is established during application bootstrap.
- Pool size is configurable via environment variables.
- The pool is registered as a global provider, accessible to all modules.
- Startup fails if the initial connection cannot be established.

## Schema Design (Users Table)

| Column | Type | Constraints | Purpose |
|--------|------|-------------|---------|
| id | UUID | PK, auto-generated | Unique identifier |
| email | VARCHAR(255) | NOT NULL, UNIQUE | Login credential |
| password_hash | VARCHAR(255) | NOT NULL | Bcrypt hash of password |
| created_at | TIMESTAMP | NOT NULL, DEFAULT NOW | Audit |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT NOW | Audit |

## Repository Responsibilities

- Repositories translate between domain entities and database rows.
- Repositories encapsulate all query logic — no SQL leaks into the application layer.
- Each module owns its own repository port and adapter.
- Cross-module data access is forbidden at the repository level.

## Migration Strategy

| Concern | Approach |
|---------|----------|
| Generation | Schema-diff tool generates SQL from schema definitions |
| Execution | Migrations run during deployment, never at application startup |
| Rollbacks | Every forward migration has a corresponding rollback script |
| Governance | Schema changes require a spec review before implementation |

---

# 11. Cache Design

## Architecture

```
┌─────────────────────────────────────────────┐
│              Application Layer               │
│                                             │
│   Uses: CacheService (abstraction)          │
└──────────────────────┬──────────────────────┘
                       │
┌──────────────────────▼──────────────────────┐
│              Cache Service                   │
│                                             │
│   Operations: get, set, del, exists         │
│   Serialization: JSON                       │
│   Key format: athena:{module}:{entity}:{id} │
└──────────────────────┬──────────────────────┘
                       │
┌──────────────────────▼──────────────────────┐
│          Redis Connection (Global)           │
│                                             │
│   Established at startup                    │
│   Retry strategy with exponential backoff   │
│   Configured via RedisConfig                │
└──────────────────────┬──────────────────────┘
                       │
                       ▼
                ┌────────────┐
                │    Redis   │
                └────────────┘
```

## Connection Resilience

| Concern | Strategy |
|---------|----------|
| Initial connection failure | Application startup fails (fail-fast) |
| Runtime disconnection | Automatic reconnection with exponential backoff |
| Max retries per request | Configurable limit (default: 3) |
| Backoff ceiling | Capped at 3 seconds between retries |

## Cache Service Contract

| Operation | Behavior |
|-----------|----------|
| `get<T>(key)` | Retrieve and deserialize; return null if absent |
| `set<T>(key, value, ttl?)` | Serialize and store with optional TTL |
| `del(key)` | Remove entry |
| `exists(key)` | Check presence without deserialization |

## Key Naming Convention

```
athena:{module}:{entity}:{identifier}
```

This convention ensures:
- No collisions between modules.
- Easy identification of ownership during debugging.
- Simple pattern-based eviction if needed.

## Cache Patterns for Future Modules

| Pattern | When to Use | Example |
|---------|-------------|---------|
| Cache-Aside | Data changes infrequently; caller controls caching | Market odds, statistics |
| Write-Through | Consistency is critical; writes update cache and store | User sessions (future) |
| Read-Through | Cache transparently loads on miss | Configuration lookups |

---

# 12. Logging Design

## Core Principles

- **Structured**: Every log entry is machine-parseable JSON.
- **Correlated**: Every entry includes a correlation ID linking it to the originating request.
- **Contextual**: Logs carry the component name, method, path, and relevant metadata.
- **Secure**: Sensitive data (passwords, tokens, secrets) is never logged.

## Log Entry Schema

| Field | Type | Description |
|-------|------|-------------|
| `level` | string | error, warn, info, debug |
| `timestamp` | ISO 8601 | When the event occurred |
| `correlationId` | UUID | Request correlation identifier |
| `context` | string | Component that emitted the log (e.g., "AuthService") |
| `message` | string | Human-readable description |
| `metadata` | object | Structured key-value pairs (userId, method, path, duration, etc.) |

## Log Levels

| Level | Usage | Environments |
|-------|-------|-------------|
| `error` | Unexpected failures requiring investigation | All |
| `warn` | Recoverable issues, degraded behavior, failed auth attempts | All |
| `info` | Business events, request lifecycle, startup/shutdown | All |
| `debug` | Detailed diagnostic information | Development only |

## Correlation ID Propagation

```
                  ┌─────────────────────────┐
 Incoming Request │  X-Correlation-Id       │
       ──────────▶│  header present?        │
                  └──────────┬──────────────┘
                             │
                   ┌─────────▼─────────┐
                   │ Yes: Use provided  │
                   │ No:  Generate UUID │
                   └─────────┬─────────┘
                             │
                   ┌─────────▼─────────┐
                   │ Store in async     │
                   │ context (thread-   │
                   │ local equivalent)  │
                   └─────────┬─────────┘
                             │
                   ┌─────────▼─────────┐
                   │ All downstream     │
                   │ services read from │
                   │ context            │
                   └─────────┬─────────┘
                             │
                   ┌─────────▼─────────┐
                   │ Response includes  │
                   │ X-Correlation-Id   │
                   │ header             │
                   └───────────────────┘
```

This approach avoids parameter drilling — services access the correlation ID from async-local storage without it being passed as a function argument.

## Logging Events

| Event | Level | Metadata |
|-------|-------|----------|
| Request received | info | method, path, user-agent |
| Request completed | info | status, duration (ms), correlationId |
| Authentication success | info | userId |
| Authentication failure | warn | email (NOT password), failure reason |
| Validation failure | warn | field names, constraint violations |
| Unexpected error | error | exception class, message, stack trace |
| Application startup | info | port, environment, timestamp |
| Dependency connected | info | dependency name, response time |
| Health check performed | debug | dependency statuses |

---

# 13. Validation Design

## Validation Layers

The platform validates data at three distinct boundaries, each with a different purpose:

```
 Client Request
       │
       ▼
┌──────────────────┐
│ Layer 1: DTO     │  Shape, type, format (declarative constraints)
│ (Input boundary) │  → 400 Bad Request on failure
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Layer 2: Domain  │  Business invariants (entity/VO construction)
│ (Business rules) │  → 422 Unprocessable Entity on failure
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Layer 3: Database│  Uniqueness, referential integrity
│ (Persistence)    │  → 409 Conflict on failure
└──────────────────┘
```

## DTO Validation Rules

| Rule | Behavior |
|------|----------|
| Whitelist | Unknown properties are stripped from the request |
| Forbid non-whitelisted | Unknown properties cause a 400 error |
| Transform | Raw JSON is auto-transformed to typed DTO instances |
| Implicit conversion | Disabled — types must match exactly |

## Validation Error Response Contract

```json
{
  "statusCode": 400,
  "error": "VALIDATION_ERROR",
  "message": "Request validation failed",
  "details": [
    {
      "field": "<field-name>",
      "constraints": ["<constraint-message-1>", "<constraint-message-2>"]
    }
  ],
  "correlationId": "<uuid>",
  "timestamp": "<ISO-8601>"
}
```

## Domain Validation Philosophy

- Domain entities validate their own invariants during construction.
- If an entity cannot be constructed in a valid state, it returns a failure result (or throws a domain exception).
- Domain validation is never bypassed — there is no "skip validation" path.

---

# 14. Exception Handling Design

## Exception Taxonomy

```
BaseException (abstract, domain-agnostic)
│
├── DomainException (business rule violations)
│   ├── InvalidCredentialsException
│   ├── UserNotFoundException
│   └── TokenExpiredException
│
├── InfrastructureException (external dependency failures)
│   ├── DatabaseConnectionException
│   └── CacheConnectionException
│
└── ApplicationException (startup/config failures)
    └── ConfigurationException
```

## Design Principles

| Principle | Rationale |
|-----------|-----------|
| Domain exceptions are HTTP-agnostic | Business rules don't know they're served over HTTP |
| Single mapping point | Only the global exception filter translates exceptions to HTTP responses |
| Fail-safe defaults | Unknown exceptions map to 500 with a generic message |
| No internal leak | Stack traces, SQL errors, and internal state never reach the client |
| Always correlated | Every error response includes the correlation ID for debugging |

## Exception-to-HTTP Mapping

| Exception Category | HTTP Status | Error Code | Client Message |
|-------------------|-------------|------------|----------------|
| DTO validation failure | 400 | VALIDATION_ERROR | Field-level details |
| Invalid credentials | 401 | INVALID_CREDENTIALS | Generic "invalid credentials" |
| Missing/expired token | 401 | UNAUTHORIZED / TOKEN_EXPIRED | Generic auth failure |
| Entity not found | 404 | NOT_FOUND | Resource not found |
| Domain rule violation | 422 | DOMAIN_ERROR | Business-meaningful message |
| Infrastructure failure | 503 | SERVICE_UNAVAILABLE | Service temporarily unavailable |
| Unknown/unhandled | 500 | INTERNAL_ERROR | Generic server error |

## Standardized Error Response Contract

| Field | Type | Always Present | Description |
|-------|------|---------------|-------------|
| statusCode | number | Yes | HTTP status code |
| error | string | Yes | Machine-readable error code |
| message | string | Yes | Human-readable description |
| details | array | No | Validation field errors (400 only) |
| correlationId | string | Yes | Request correlation ID |
| timestamp | string | Yes | ISO 8601 timestamp |

## Logging Behavior on Errors

| Status Range | Logging |
|-------------|---------|
| 4xx | `warn` level — client errors, auth failures |
| 5xx | `error` level — full stack trace, request context, correlation ID |

---

# 15. Health Monitoring Design

## Endpoints

| Endpoint | Purpose | Authentication | Use Case |
|----------|---------|---------------|----------|
| `GET /health` | Liveness probe | Public | Container orchestrator, uptime monitors |
| `GET /health/ready` | Readiness probe | Public | Load balancer, deployment verification |

## Health Status Model

| Status | Meaning | HTTP Code |
|--------|---------|-----------|
| `healthy` | All dependencies operational | 200 |
| `degraded` | Non-critical dependency unavailable, platform functional | 200 |
| `unhealthy` | Critical dependency unavailable, platform non-functional | 503 |

## Dependency Health Checks

| Dependency | Check Method | Timeout | Criticality |
|------------|-------------|---------|-------------|
| PostgreSQL | Lightweight query (`SELECT 1`) | 3 seconds | Critical |
| Redis | `PING` command | 2 seconds | Non-critical |

## Health Response Contract

```json
{
  "status": "healthy | degraded | unhealthy",
  "timestamp": "<ISO-8601>",
  "uptime": "<seconds>",
  "checks": {
    "<dependency>": {
      "status": "healthy | unhealthy",
      "responseTime": "<milliseconds>",
      "error": "<message, only if unhealthy>"
    }
  }
}
```

## Degradation Strategy

- If Redis is unavailable: status = `degraded`. Platform continues without caching.
- If PostgreSQL is unavailable: status = `unhealthy`. Platform cannot serve authenticated requests.

---

# 16. Configuration Management Design

## Principles

| Principle | Behavior |
|-----------|----------|
| Environment-sourced | All configuration comes from environment variables |
| Validated at startup | Missing or invalid values prevent application boot |
| Immutable at runtime | Configuration objects are frozen after validation |
| Typed and injectable | Configuration is available as strongly-typed services via DI |
| Secure | Secrets never appear in logs, error messages, or API responses |

## Configuration Domains

| Domain | Variables | Purpose |
|--------|-----------|---------|
| Application | NODE_ENV, APP_PORT, APP_NAME | General application settings |
| Database | DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD, DB_POOL_SIZE | PostgreSQL connection |
| Redis | REDIS_HOST, REDIS_PORT, REDIS_PASSWORD, REDIS_DB | Cache connection |
| Authentication | JWT_SECRET, JWT_REFRESH_SECRET, JWT_ACCESS_EXPIRES, JWT_REFRESH_EXPIRES | Token generation |

## Startup Sequence

```
 Environment Variables
       │
       ▼
┌──────────────────────┐
│ Load raw values       │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Instantiate typed     │
│ config schemas        │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐     ┌────────────────────────┐
│ Validate constraints  │────▶│ FAIL: Log error, exit  │
└──────────┬───────────┘     └────────────────────────┘
           │ PASS
           ▼
┌──────────────────────┐
│ Freeze objects        │
│ (Object.freeze)       │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Register in DI        │
│ container (global)    │
└──────────────────────┘
```

## Defaults and Overrides

| Variable | Default | Required |
|----------|---------|----------|
| APP_PORT | 3000 | No |
| APP_NAME | "athena" | No |
| DB_POOL_SIZE | 10 | No |
| JWT_ACCESS_EXPIRES | 900 (15 min) | No |
| JWT_REFRESH_EXPIRES | 604800 (7 days) | No |
| All secrets | — | Yes (no defaults for secrets) |

---

# 17. API Documentation Design

## Approach

- OpenAPI 3.0 specification auto-generated from controllers and DTOs.
- Interactive documentation served at a dedicated endpoint.
- Protected endpoints visually indicate authentication requirements (lock icon).
- DTOs include example values for easier client integration.
- Endpoints grouped by module via tags.

## Endpoint

| Path | Purpose | Auth |
|------|---------|------|
| `GET /api/docs` | Interactive API documentation | Public |

## Behavior

- Available in all environments.
- Self-updating — reflects the current state of controllers and DTOs.
- No runtime performance impact on API endpoints.
- Serves as the single source of truth for client developers.

---

# 18. Application Bootstrap Design

## Startup Sequence

```
Process Start
  │
  ├─ 1. Load environment variables
  │
  ├─ 2. Validate configuration schemas
  │     └─ FAIL → Log error, exit(1)
  │
  ├─ 3. Create application instance
  │
  ├─ 4. Establish PostgreSQL connection pool
  │     └─ FAIL → Log error, exit(1)
  │
  ├─ 5. Establish Redis connection
  │     └─ FAIL → Log error, exit(1)
  │
  ├─ 6. Register global middleware pipeline
  │     ├─ Correlation ID interceptor
  │     ├─ Logging interceptor
  │     ├─ Authentication guard (global, with public opt-out)
  │     ├─ Validation pipe
  │     └─ Exception filter
  │
  ├─ 7. Configure API documentation
  │
  ├─ 8. Bind HTTP listener to configured port
  │
  └─ 9. Log startup complete (port, environment, timestamp)
```

## Failure Philosophy

- **Fail fast**: Any critical initialization failure terminates the process immediately.
- **Structured failure**: The error is logged with full context before exit.
- **Recovery delegation**: Docker Compose restart policy handles automatic retry.
- **No partial state**: The application either starts fully healthy or not at all.

## Shutdown Behavior

- On SIGTERM/SIGINT, the application initiates graceful shutdown.
- In-flight requests are allowed to complete (with a configurable timeout).
- Database and Redis connections are closed cleanly.
- A shutdown log entry is emitted.

---

# 19. Security Design

## Defense-in-Depth Layers

| Layer | Protection | Mechanism |
|-------|-----------|-----------|
| Transport | Data in transit | HTTPS (terminated at reverse proxy) |
| Authentication | Identity verification | JWT with separate access/refresh secrets |
| Authorization | Resource access control | Global guard + public route opt-out |
| Input | Injection prevention | Whitelist validation, type coercion disabled |
| Data | Cross-user isolation | User ID filter on all repository queries |
| Secrets | Credential protection | Environment variables only; bcrypt for passwords |
| Output | Information leakage | Generic error messages; sensitive data stripped from logs |

## Data Isolation Model

```
 Request with JWT (sub: user-123)
       │
       ▼
┌──────────────────────────────────┐
│ Auth Guard extracts user context │
└──────────────┬───────────────────┘
               │
               ▼
┌──────────────────────────────────┐
│ Controller passes userId to      │
│ application service              │
└──────────────┬───────────────────┘
               │
               ▼
┌──────────────────────────────────┐
│ Repository queries ALWAYS filter │
│ by userId (WHERE user_id = ?)    │
└──────────────────────────────────┘
```

Every data-access operation is scoped to the authenticated user. There is no administrative "see all users' data" path in the Backend Foundation.

## Password Security

| Concern | Strategy |
|---------|----------|
| Storage | One-way bcrypt hash with configurable cost factor (default: 12 rounds) |
| Comparison | Constant-time comparison to prevent timing attacks |
| Transport | Passwords accepted only over HTTPS, never logged |
| Complexity | Enforced via DTO validation (minimum 8 characters) |

## Future Security Enhancements (Out of Scope for v1)

- Rate limiting on authentication endpoints.
- Account lockout after repeated failures.
- Token revocation / blacklisting.
- RBAC with role-based guards.
- Multi-factor authentication.
- CORS per-origin configuration.

---

# 20. Extension Points

The Backend Foundation is the platform layer. Every future Athena module builds upon it without requiring modifications to the foundation itself.

## Integration Pattern for New Modules

```
┌────────────────────────────────────────────────────────────────┐
│                     New Business Module                          │
│                                                                │
│   1. Define ports (domain/ports/)                              │
│   2. Implement adapters (infrastructure/adapters/)             │
│   3. Consume global modules: Database, Cache, Logger, Config   │
│   4. Protected by global auth guard automatically              │
│   5. Access user context via CurrentUser decorator             │
│   6. Follow same domain/application/infrastructure structure   │
└────────────────────────────────────────────────────────────────┘
```

## Planned Extension Paths

| Extension | Foundation Impact | Approach |
|-----------|------------------|----------|
| RBAC (Role-Based Access Control) | None — additive | Add Role entity, RolesGuard; existing guard unchanged |
| Event Bus (cross-module) | None — additive | New global EventBusModule in common/; modules publish/subscribe |
| Audit Trail | None — additive | New AuditModule subscribes to events; uses Database + Logger |
| WebSocket Gateway | None — additive | New module; reuses auth guard for socket authentication |
| Multi-factor Authentication | None — additive | Extends auth flow; existing token infrastructure reused |
| External Identity Providers | Adapter replacement | New adapter implements TokenServicePort for OIDC |
| Additional Databases | Adapter addition | New connection pool module following same global pattern |

## Module Boundary Rules

| Rule | Enforcement |
|------|-------------|
| Modules never import another module's domain internals | Code review, lint rules |
| Cross-module communication uses DTOs or domain events | Architectural convention |
| Shared infrastructure lives in `common/` only | Directory structure |
| Each module owns its database tables exclusively | No cross-module queries |
| Global modules are imported once, available everywhere | NestJS @Global decorator |

---

# 21. Design Decisions

| # | Decision | Rationale | Alternatives Considered |
|---|----------|-----------|------------------------|
| 1 | Symbol-based DI tokens | Type-safe port injection; avoids string-key collisions | String tokens, class-based tokens |
| 2 | Global auth guard with public opt-out | Secure by default; developers must explicitly expose endpoints | Per-route guard application |
| 3 | Async-local storage for correlation | No parameter drilling; clean service signatures | Explicit parameter passing, request-scoped providers |
| 4 | Pino for structured logging | Fastest JSON logger for Node.js; low overhead | Winston, Bunyan |
| 5 | Separate access/refresh signing secrets | Compromise of one doesn't compromise the other | Single shared secret |
| 6 | Frozen configuration objects | Guarantees runtime immutability (FR-009) | Getter-only proxies, deep-readonly types |
| 7 | Repository port per module | Each module owns its persistence contract; no shared repositories | Shared generic repository |
| 8 | Single global exception filter | One place to maintain error mapping logic | Per-module filters |
| 9 | Domain exceptions without HTTP semantics | Clean separation; domain doesn't know about HTTP | HTTP-aware exceptions |
| 10 | Connection pool at startup (fail-fast) | No request served against unhealthy infrastructure | Lazy connection on first query |
| 11 | Migrations at deploy-time, not startup | Separates concerns; prevents migration race conditions in scaled environments | Auto-migrate on boot |
| 12 | Cache-aside as default pattern | Simple, explicit, caller controls caching behavior | Write-through for all |

---

# 22. API Contract Summary

## Authentication Endpoints

| Method | Path | Auth | Request Body | Success Response |
|--------|------|------|-------------|-----------------|
| POST | /auth/login | Public | `{ email, password }` | `200 { accessToken, refreshToken }` |
| POST | /auth/refresh | Public | `{ refreshToken }` | `200 { accessToken, refreshToken }` |

## Health Endpoints

| Method | Path | Auth | Success Response |
|--------|------|------|-----------------|
| GET | /health | Public | `200 { status, timestamp, uptime, checks }` |
| GET | /health/ready | Public | `200 { status, timestamp, checks }` |

## Documentation Endpoint

| Method | Path | Auth | Response |
|--------|------|------|----------|
| GET | /api/docs | Public | Interactive OpenAPI UI |

## Standard Response Headers

| Header | Value | Purpose |
|--------|-------|---------|
| X-Correlation-Id | UUID | Request tracing across systems |
| Content-Type | application/json | Response format |

---

# 23. Traceability Matrix

| Requirement | Design Section |
|-------------|---------------|
| FR-001 (authenticate with credentials) | §8 Authentication Design — Login Sequence |
| FR-002 (issue access token) | §8 Authentication Design — Token Architecture |
| FR-003 (issue refresh token) | §8 Authentication Design — Token Architecture |
| FR-004 (reject invalid credentials) | §8 Authentication Design — Login Sequence (failure path) |
| FR-005 (reject unauthenticated requests) | §8 Protected Route Access Sequence |
| FR-006 (execute in user context) | §8 Route Protection Strategy, §19 Data Isolation |
| FR-007 (load config before requests) | §16 Configuration Management, §18 Bootstrap Sequence |
| FR-008 (prevent startup without config) | §16 Startup Sequence (fail path) |
| FR-009 (immutable configuration) | §16 Principles (frozen objects) |
| FR-010 (health endpoints) | §15 Health Monitoring — Endpoints |
| FR-011 (dependency status in health) | §15 Dependency Health Checks |
| FR-012 (log every request) | §12 Logging Events (request received/completed) |
| FR-013 (log unexpected failures) | §12 Logging Events (unexpected error) |
| FR-014 (correlation identifier) | §12 Correlation ID Propagation |
| FR-015 (validate before processing) | §13 Validation Layers (Layer 1: DTO) |
| FR-016 (standardized validation errors) | §13 Validation Error Response Contract |
| FR-017 (standardized error responses) | §14 Standardized Error Response Contract |
| FR-018 (record unexpected errors) | §14 Logging Behavior on Errors |
| FR-019 (persistence connection at startup) | §10 Connection Management, §18 Bootstrap step 4 |
| FR-020 (persistence in health check) | §15 Dependency Health Checks (PostgreSQL) |
| FR-021 (cache connection at startup) | §11 Connection Resilience, §18 Bootstrap step 5 |
| FR-022 (cache in health check) | §15 Dependency Health Checks (Redis) |
| FR-023 (interactive API docs) | §17 API Documentation Design |
| FR-024 (auth requirements in docs) | §17 Approach (lock icon on protected endpoints) |
| BR-001 (request belongs to one user) | §8 Token Payloads (sub claim), §19 Data Isolation |
| BR-002 (independent workspace) | §19 Data Isolation Model |
| BR-003 (no cross-user access) | §19 Data Isolation (repository WHERE clause) |
| BR-004 (every request traceable) | §12 Correlation ID Propagation |
| BR-005 (config immutable at runtime) | §16 Principles (Object.freeze) |
| BR-006 (credentials not in plain text) | §19 Password Security (bcrypt) |
| BR-007 (auth required for protected resources) | §8 Route Protection Strategy |

---

*End of Technical Design — Backend Foundation Module v2.0*
