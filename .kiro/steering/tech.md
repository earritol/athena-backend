# Athena — Tech Stack & Build System

## Core Stack

| Layer | Technology |
|-------|-----------|
| Language | TypeScript (strict mode) |
| Runtime | Node.js |
| Framework | NestJS |
| ORM | Drizzle ORM |
| Database | PostgreSQL |
| Cache | Redis (ioredis client) |
| Auth | JWT (@nestjs/jwt + Passport) |
| Validation | class-validator + class-transformer |
| Logging | Pino (structured JSON) |
| Hashing | bcrypt |
| Containerization | Docker + Docker Compose |
| Deployment | Oracle Cloud (Ubuntu 20.04 LTS, ARM) |

## Architecture Pattern

- **Modular Monolith** with **Hexagonal Architecture** (Ports and Adapters)
- Domain layer has zero infrastructure dependencies
- External dependencies accessed only through port interfaces
- Adapters are replaceable without touching business logic
- Event-driven cross-module communication via internal event bus

## Key Libraries

- `drizzle-orm` / `drizzle-kit` — schema definitions, queries, migrations
- `@nestjs/jwt` / `@nestjs/passport` — authentication
- `class-validator` / `class-transformer` — request DTO validation
- `ioredis` — Redis client
- `pg` (Pool) — PostgreSQL connection pooling
- `pino` — structured logging

## Common Commands

```bash
# Database migrations
drizzle-kit generate    # Generate migration from schema changes
drizzle-kit migrate     # Apply pending migrations

# Development (Docker)
docker compose up       # Start all services (postgres, redis, app)
docker compose down     # Stop all services
```

## Configuration

- All config loaded from environment variables (validated at startup via typed config schemas)
- Startup fails fast if mandatory config is missing
- Config is immutable at runtime
- Secrets never stored in source code — use `.env` files (see `.env.example`)

## Testing Approach

- Unit tests: domain and application layers (no infrastructure mocks needed for domain)
- Integration tests: adapter implementations against real databases
- E2E tests: full request lifecycle
- Port interfaces enable easy mocking for unit tests
