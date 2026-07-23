# Athena — Project Structure

## Top-Level Layout

```
athena-backend/
├── docs/                    # Architecture documentation (vision, requirements, domain model, ADRs, roadmap)
├── specs/                   # Feature specs (requirements → design → tasks)
├── src/                     # Application source code
│   ├── main.ts              # Entry point
│   ├── app.module.ts        # Root NestJS module
│   ├── modules/             # Business modules (one per domain)
│   ├── common/              # Cross-cutting infrastructure
│   └── shared/              # Shared kernel (base entities, Result type, domain events)
└── test/                    # E2E tests and test utilities
```

## Module Structure (Hexagonal Architecture)

Each module under `src/modules/` follows this layout:

```
modules/{module-name}/
├── domain/
│   ├── entities/            # Domain entities (pure business objects)
│   ├── value-objects/       # Immutable value types
│   └── ports/               # Port interfaces (abstractions for external deps)
├── application/
│   ├── commands/            # Command objects for use cases
│   ├── services/            # Application services (use case orchestration)
│   └── dto/                 # Data Transfer Objects (input/output shapes)
├── infrastructure/
│   ├── adapters/            # Driven adapters (implements ports — DB, cache, APIs)
│   ├── controllers/         # Driving adapters (HTTP controllers)
│   ├── guards/              # Auth guards
│   ├── strategies/          # Passport strategies
│   └── decorators/          # Custom decorators
└── {module-name}.module.ts  # NestJS module definition
```

## Common Infrastructure (`src/common/`)

```
common/
├── config/                  # Typed config schemas (app, database, redis, auth)
├── database/                # Drizzle connection, schema definitions, migrations
├── cache/                   # Redis connection and CacheService
├── logger/                  # Structured logging with correlation IDs
├── exceptions/              # Domain exceptions, global exception filter, error DTOs
├── interceptors/            # Logging interceptor, correlation ID interceptor
├── pipes/                   # Global validation pipe
└── decorators/              # Shared decorators (@Public, etc.)
```

## Shared Kernel (`src/shared/kernel/`)

- `base.entity.ts` — Abstract base entity (id, timestamps)
- `result.ts` — Result<T, E> monad for error handling without exceptions
- `domain-event.ts` — Base domain event interface

## Planned Modules

| Module | Domain |
|--------|--------|
| `auth` | Authentication and user identity |
| `health` | Platform health monitoring |
| `users` | User management |
| `strategy` | Trading strategy configuration and evaluation |
| `market` | Market data from exchanges |
| `statistics` | Football statistics collection |
| `opportunity` | Opportunity detection |
| `trading` | Position and trade lifecycle |
| `execution` | Bet placement with Matchbook |
| `risk` | Risk management and limits |
| `audit` | Event logging and audit trail |

## Key Conventions

- **Domain layer** imports nothing from `@nestjs/*`, `drizzle-orm`, `ioredis`, or any infrastructure package
- **Ports** are TypeScript interfaces defined in the domain layer
- **Adapters** implement ports and live in the infrastructure layer
- **DI tokens** use `Symbol('PortName')` for injection binding
- **Each module owns its data** — no cross-module database access
- **File naming**: kebab-case with suffix (e.g., `user.entity.ts`, `auth.service.ts`, `drizzle-user.repository.ts`)
- **Cache keys**: `athena:{module}:{entity}:{identifier}`
