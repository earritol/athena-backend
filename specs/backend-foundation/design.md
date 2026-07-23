# Backend Foundation — Technical Design

## Document Information

| Field | Value |
|-------|-------|
| Module | Backend Foundation |
| Project | Athena |
| Version | 1.0 |
| Status | Draft |
| Owner | Athena Development Team |
| Last Updated | July 2026 |

---

# 1. Architecture Overview

## Design Philosophy

The Backend Foundation implements a Hexagonal Architecture (Ports and Adapters) within a Modular Monolith structure. Business logic remains isolated from infrastructure concerns through explicit port interfaces and adapter implementations.

## Architectural Style

- **Pattern**: Hexagonal Architecture (Ports and Adapters)
- **Structure**: Modular Monolith
- **Communication**: Synchronous REST for external clients, internal event bus for cross-module communication
- **Framework**: NestJS
- **Language**: TypeScript (strict mode)
- **ORM**: Drizzle ORM
- **Database**: PostgreSQL
- **Cache**: Redis

## Guiding Principles

- Domain logic has zero infrastructure dependencies.
- Every external dependency is accessed through a port interface.
- Adapters are replaceable without affecting business rules.
- Each module owns its own data and exposes behavior through well-defined APIs.
- Configuration is validated at startup; runtime is immutable.
- Every request is traceable end-to-end.

---

# 2. Module Responsibilities

The Backend Foundation provides cross-cutting platform capabilities consumed by all future modules.

| Responsibility | Description |
|----------------|-------------|
| Application Bootstrap | Initialize the application, validate configuration, establish infrastructure connections |
| Configuration | Load, validate, and expose environment-based configuration |
| Authentication | Verify user identity, issue tokens, manage sessions |
| Authorization Foundation | Provide guards and decorators for protecting resources |
| Health Monitoring | Expose health status of the application and its dependencies |
| Request Validation | Validate incoming payloads before processing |
| Error Handling | Normalize all errors into standardized API responses |
| Logging | Produce structured, correlated logs for every operation |
| Persistence Foundation | Provide database connectivity, schema management, and repository patterns |
| Cache Foundation | Provide distributed cache connectivity and access patterns |
| API Documentation | Generate interactive OpenAPI documentation |

---

# 3. Internal Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                        External Clients                              │
│                  (Dashboard, CLI, Mobile)                            │
└────────────────────────────┬────────────────────────────────────────┘
                             │ HTTP/REST
┌────────────────────────────▼────────────────────────────────────────┐
│                      DRIVING ADAPTERS                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │ Auth         │  │ Health       │  │ API Documentation        │  │
│  │ Controller   │  │ Controller   │  │ (Swagger)                │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────────────────────┘  │
└─────────┼──────────────────┼────────────────────────────────────────┘
          │                  │
┌─────────▼──────────────────▼────────────────────────────────────────┐
│                      APPLICATION LAYER                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │ Auth         │  │ Health       │  │ Config                   │  │
│  │ Service      │  │ Service      │  │ Service                  │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────────────────────┘  │
└─────────┼──────────────────┼────────────────────────────────────────┘
          │                  │
┌─────────▼──────────────────▼────────────────────────────────────────┐
│                      DOMAIN LAYER                                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │ User         │  │ Token        │  │ Credential               │  │
│  │ Entity       │  │ Value Object │  │ Value Object             │  │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
          │                  │
┌─────────▼──────────────────▼────────────────────────────────────────┐
│                      DRIVEN ADAPTERS                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │ PostgreSQL   │  │ Redis        │  │ Bcrypt                   │  │
│  │ Adapter      │  │ Adapter      │  │ Adapter                  │  │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

# 4. Package Structure

```
src/
├── app.module.ts                         # Root application module
├── main.ts                               # Application entry point
│
├── modules/
│   ├── auth/
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   └── user.entity.ts        # User domain entity
│   │   │   ├── value-objects/
│   │   │   │   ├── email.vo.ts           # Email value object
│   │   │   │   ├── password.vo.ts        # Hashed password value object
│   │   │   │   └── token-pair.vo.ts      # Access + Refresh token pair
│   │   │   └── ports/
│   │   │       ├── user.repository.port.ts       # User persistence port
│   │   │       ├── token.service.port.ts         # Token generation/validation port
│   │   │       └── hash.service.port.ts          # Password hashing port
│   │   ├── application/
│   │   │   ├── commands/
│   │   │   │   ├── login.command.ts
│   │   │   │   └── refresh-token.command.ts
│   │   │   ├── services/
│   │   │   │   └── auth.service.ts       # Authentication use cases
│   │   │   └── dto/
│   │   │       ├── login.dto.ts
│   │   │       ├── login-response.dto.ts
│   │   │       └── refresh-token.dto.ts
│   │   ├── infrastructure/
│   │   │   ├── adapters/
│   │   │   │   ├── drizzle-user.repository.ts   # PostgreSQL user repository
│   │   │   │   ├── jwt-token.service.ts          # JWT token adapter
│   │   │   │   └── bcrypt-hash.service.ts        # Bcrypt hashing adapter
│   │   │   ├── guards/
│   │   │   │   └── jwt-auth.guard.ts             # Route protection guard
│   │   │   ├── strategies/
│   │   │   │   └── jwt.strategy.ts               # Passport JWT strategy
│   │   │   └── decorators/
│   │   │       └── current-user.decorator.ts     # Extract authenticated user
│   │   └── auth.module.ts
│   │
│   └── health/
│       ├── application/
│       │   └── services/
│       │       └── health.service.ts
│       ├── infrastructure/
│       │   └── controllers/
│       │       └── health.controller.ts
│       └── health.module.ts
│
├── common/
│   ├── config/
│   │   ├── app.config.ts                 # Application configuration schema
│   │   ├── database.config.ts            # Database configuration schema
│   │   ├── redis.config.ts               # Redis configuration schema
│   │   ├── auth.config.ts                # Auth configuration schema
│   │   └── config.module.ts              # Configuration module
│   ├── database/
│   │   ├── database.module.ts            # Drizzle connection setup
│   │   ├── schema/                       # Drizzle schema definitions
│   │   │   └── users.schema.ts
│   │   └── migrations/                   # Database migrations
│   ├── cache/
│   │   ├── cache.module.ts               # Redis connection setup
│   │   └── cache.service.ts              # Cache access patterns
│   ├── logger/
│   │   ├── logger.module.ts
│   │   └── logger.service.ts             # Structured logging with correlation
│   ├── exceptions/
│   │   ├── domain.exception.ts           # Base domain exception
│   │   ├── http-exception.filter.ts      # Global exception filter
│   │   └── error-response.dto.ts         # Standardized error shape
│   ├── interceptors/
│   │   ├── logging.interceptor.ts        # Request/response logging
│   │   └── correlation-id.interceptor.ts # Correlation ID injection
│   ├── pipes/
│   │   └── validation.pipe.ts            # Global validation pipe
│   └── decorators/
│       └── public.decorator.ts           # Mark endpoints as public
│
├── shared/
│   └── kernel/
│       ├── base.entity.ts                # Abstract base entity (id, timestamps)
│       ├── result.ts                     # Result<T, E> monad
│       └── domain-event.ts              # Base domain event interface
│
└── test/
    ├── e2e/
    └── utils/
        └── test-database.ts              # Test database utilities
```

---

# 5. Hexagonal Architecture Implementation

## Layers

### Domain Layer

The innermost layer containing business entities, value objects, and port interfaces. It has zero dependencies on any framework or infrastructure library.

**Contents:**
- Entities (User)
- Value Objects (Email, Password, TokenPair)
- Port Interfaces (repository ports, service ports)
- Domain Exceptions

**Rules:**
- No imports from `@nestjs/*`, `drizzle-orm`, `ioredis`, or any infrastructure package.
- All dependencies are expressed as abstract port interfaces.
- Domain logic is unit-testable without mocks of infrastructure.

### Application Layer

Orchestrates use cases by coordinating domain entities and invoking ports. Contains service classes, command/query handlers, and DTOs.

**Contents:**
- Application Services (AuthService, HealthService)
- Commands / Queries
- DTOs (Data Transfer Objects)

**Rules:**
- Depends only on the Domain Layer.
- Receives port implementations via Dependency Injection.
- Contains no direct infrastructure calls.

### Infrastructure Layer

Implements port interfaces with concrete technologies. Contains adapters, guards, strategies, database schemas, and framework configuration.

**Contents:**
- Driven Adapters (DrizzleUserRepository, JwtTokenService, BcryptHashService)
- Driving Adapters (Controllers, Guards, Strategies)
- Database schemas and migrations
- Framework modules and configuration

**Rules:**
- Implements port interfaces defined in the Domain Layer.
- May depend on external libraries (drizzle-orm, ioredis, @nestjs/jwt, bcrypt).
- Never imported directly by the Application or Domain layers.

---

# 6. Ports and Adapters

## Ports (Interfaces)

### Driven Ports (Outgoing)

| Port | Responsibility | Location |
|------|---------------|----------|
| `UserRepositoryPort` | Persist and retrieve user entities | `modules/auth/domain/ports/` |
| `TokenServicePort` | Generate and validate JWT tokens | `modules/auth/domain/ports/` |
| `HashServicePort` | Hash and compare passwords | `modules/auth/domain/ports/` |

### Driving Ports (Incoming)

| Port | Responsibility | Location |
|------|---------------|----------|
| `AuthService` | Authenticate users, refresh tokens | `modules/auth/application/services/` |
| `HealthService` | Report system health | `modules/health/application/services/` |

## Adapters (Implementations)

### Driven Adapters (Outgoing)

| Adapter | Implements | Technology |
|---------|-----------|------------|
| `DrizzleUserRepository` | `UserRepositoryPort` | Drizzle ORM + PostgreSQL |
| `JwtTokenService` | `TokenServicePort` | @nestjs/jwt |
| `BcryptHashService` | `HashServicePort` | bcrypt |

### Driving Adapters (Incoming)

| Adapter | Drives | Technology |
|---------|--------|------------|
| `AuthController` | `AuthService` | NestJS HTTP Controller |
| `HealthController` | `HealthService` | NestJS HTTP Controller |
| `JwtAuthGuard` | Route Protection | NestJS Guard + Passport |

## Port Interface Examples

```typescript
// user.repository.port.ts
export interface UserRepositoryPort {
  findByEmail(email: string): Promise<User | null>;
  findById(id: string): Promise<User | null>;
  save(user: User): Promise<User>;
}
```

```typescript
// token.service.port.ts
export interface TokenServicePort {
  generateAccessToken(payload: TokenPayload): string;
  generateRefreshToken(payload: TokenPayload): string;
  verifyAccessToken(token: string): TokenPayload;
  verifyRefreshToken(token: string): TokenPayload;
}
```

```typescript
// hash.service.port.ts
export interface HashServicePort {
  hash(plain: string): Promise<string>;
  compare(plain: string, hashed: string): Promise<boolean>;
}
```

---

# 7. Request Lifecycle

## Standard Request Flow

```
Client Request
     │
     ▼
┌─────────────────────────┐
│ Correlation ID          │  ← Interceptor assigns unique ID (X-Correlation-Id)
│ Interceptor             │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ Logging Interceptor     │  ← Logs method, URL, start time
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ JWT Auth Guard           │  ← Validates token (skipped if @Public())
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ Validation Pipe          │  ← Validates request body/params via class-validator
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ Controller               │  ← Driving adapter; delegates to Application Service
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ Application Service      │  ← Orchestrates use case; invokes ports
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ Driven Adapters          │  ← PostgreSQL, Redis, external services
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ Response                 │  ← Serialized DTO returned to client
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ Logging Interceptor      │  ← Logs status, duration, correlation ID
└─────────────────────────┘
```

## Error Flow

When any layer throws an exception:

```
Exception Thrown
     │
     ▼
┌─────────────────────────┐
│ HttpExceptionFilter      │  ← Catches all exceptions
├─────────────────────────┤
│ 1. Identifies exception  │
│    type                  │
│ 2. Maps to HTTP status   │
│ 3. Builds standardized   │
│    error response        │
│ 4. Logs error details    │
│ 5. Preserves correlation │
│    ID                    │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ Standardized Error       │
│ Response                 │
│ {                        │
│   statusCode: number     │
│   error: string          │
│   message: string        │
│   correlationId: string  │
│   timestamp: string      │
│ }                        │
└─────────────────────────┘
```

---

# 8. Authentication Flow

## Login Sequence

```
Client                  AuthController       AuthService          UserRepo        HashService      TokenService
  │                          │                    │                  │                │                │
  │  POST /auth/login        │                    │                  │                │                │
  │  {email, password}       │                    │                  │                │                │
  │─────────────────────────▶│                    │                  │                │                │
  │                          │  login(dto)        │                  │                │                │
  │                          │───────────────────▶│                  │                │                │
  │                          │                    │  findByEmail()   │                │                │
  │                          │                    │─────────────────▶│                │                │
  │                          │                    │◀─────────────────│                │                │
  │                          │                    │                  │                │                │
  │                          │                    │  compare()       │                │                │
  │                          │                    │─────────────────────────────────▶│                │
  │                          │                    │◀─────────────────────────────────│                │
  │                          │                    │                  │                │                │
  │                          │                    │  generateAccessToken()           │                │
  │                          │                    │─────────────────────────────────────────────────▶│
  │                          │                    │  generateRefreshToken()          │                │
  │                          │                    │─────────────────────────────────────────────────▶│
  │                          │                    │◀─────────────────────────────────────────────────│
  │                          │◀──────────────────│                  │                │                │
  │  200 {accessToken,       │                    │                  │                │                │
  │       refreshToken}      │                    │                  │                │                │
  │◀─────────────────────────│                    │                  │                │                │
```

## Token Refresh Sequence

```
Client                  AuthController       AuthService          TokenService
  │                          │                    │                     │
  │  POST /auth/refresh      │                    │                     │
  │  {refreshToken}          │                    │                     │
  │─────────────────────────▶│                    │                     │
  │                          │  refresh(dto)      │                     │
  │                          │───────────────────▶│                     │
  │                          │                    │  verifyRefresh()    │
  │                          │                    │────────────────────▶│
  │                          │                    │◀────────────────────│
  │                          │                    │                     │
  │                          │                    │  generateAccess()   │
  │                          │                    │────────────────────▶│
  │                          │                    │◀────────────────────│
  │                          │◀──────────────────│                     │
  │  200 {accessToken,       │                    │                     │
  │       refreshToken}      │                    │                     │
  │◀─────────────────────────│                    │                     │
```

## Token Strategy

| Token | Purpose | Lifetime | Storage |
|-------|---------|----------|---------|
| Access Token | Authorize API requests | Short-lived (15 min) | Client memory |
| Refresh Token | Obtain new access tokens | Long-lived (7 days) | Client secure storage |

### Access Token Payload

```typescript
interface AccessTokenPayload {
  sub: string;        // User ID
  email: string;      // User email
  iat: number;        // Issued at
  exp: number;        // Expiration
}
```

### Refresh Token Payload

```typescript
interface RefreshTokenPayload {
  sub: string;        // User ID
  type: 'refresh';    // Token type discriminator
  iat: number;
  exp: number;
}
```

---

# 9. Dependency Injection Strategy

## Approach

NestJS's built-in IoC container manages all dependency injection. Port interfaces are bound to their adapter implementations using custom provider tokens.

## Injection Tokens

```typescript
// tokens.ts
export const USER_REPOSITORY = Symbol('UserRepositoryPort');
export const TOKEN_SERVICE = Symbol('TokenServicePort');
export const HASH_SERVICE = Symbol('HashServicePort');
```

## Module Registration

```typescript
// auth.module.ts
@Module({
  providers: [
    AuthService,
    {
      provide: USER_REPOSITORY,
      useClass: DrizzleUserRepository,
    },
    {
      provide: TOKEN_SERVICE,
      useClass: JwtTokenService,
    },
    {
      provide: HASH_SERVICE,
      useClass: BcryptHashService,
    },
  ],
  controllers: [AuthController],
})
export class AuthModule {}
```

## Service Injection

```typescript
// auth.service.ts
@Injectable()
export class AuthService {
  constructor(
    @Inject(USER_REPOSITORY)
    private readonly userRepository: UserRepositoryPort,

    @Inject(TOKEN_SERVICE)
    private readonly tokenService: TokenServicePort,

    @Inject(HASH_SERVICE)
    private readonly hashService: HashServicePort,
  ) {}
}
```

## Benefits

- Adapters are swappable without changing application code.
- Unit tests inject mock implementations directly.
- Port interfaces enforce contracts at compile time.
- New modules follow the same pattern for consistency.

---

# 10. Persistence Strategy

## Technology

- **ORM**: Drizzle ORM
- **Database**: PostgreSQL
- **Migrations**: Drizzle Kit

## Connection Management

The `DatabaseModule` establishes a single connection pool during application startup. The pool is shared across all modules through NestJS's dependency injection.

```typescript
// database.module.ts
@Global()
@Module({
  providers: [
    {
      provide: DRIZZLE_CONNECTION,
      useFactory: async (config: DatabaseConfig) => {
        const pool = new Pool({
          host: config.host,
          port: config.port,
          database: config.name,
          user: config.user,
          password: config.password,
          max: config.poolSize,
        });
        return drizzle(pool, { schema });
      },
      inject: [DatabaseConfig],
    },
  ],
  exports: [DRIZZLE_CONNECTION],
})
export class DatabaseModule {}
```

## Schema Definition

```typescript
// schema/users.schema.ts
export const users = pgTable('users', {
  id: uuid('id').primaryKey().defaultRandom(),
  email: varchar('email', { length: 255 }).notNull().unique(),
  passwordHash: varchar('password_hash', { length: 255 }).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
});
```

## Repository Pattern

Each module defines its own repository port in the domain layer and implements it as a Drizzle adapter in the infrastructure layer. Repositories accept the Drizzle connection via DI and expose only domain-meaningful operations.

## Migration Strategy

- Migrations are generated using `drizzle-kit generate`.
- Migrations run during deployment, not during application startup.
- Rollback scripts are maintained alongside forward migrations.
- Schema changes go through the spec process before implementation.

---

# 11. Cache Strategy

## Technology

- **Store**: Redis
- **Client**: ioredis

## Connection Management

The `CacheModule` establishes a Redis connection during application startup and exposes a `CacheService` for typed cache operations.

```typescript
// cache.module.ts
@Global()
@Module({
  providers: [
    {
      provide: REDIS_CLIENT,
      useFactory: (config: RedisConfig) => {
        return new Redis({
          host: config.host,
          port: config.port,
          password: config.password,
          db: config.db,
          maxRetriesPerRequest: 3,
          retryStrategy: (times) => Math.min(times * 100, 3000),
        });
      },
      inject: [RedisConfig],
    },
    CacheService,
  ],
  exports: [CacheService],
})
export class CacheModule {}
```

## Cache Service API

```typescript
export class CacheService {
  async get<T>(key: string): Promise<T | null>;
  async set<T>(key: string, value: T, ttlSeconds?: number): Promise<void>;
  async del(key: string): Promise<void>;
  async exists(key: string): Promise<boolean>;
}
```

## Cache Patterns

| Use Case | Pattern | TTL |
|----------|---------|-----|
| Market data | Cache-Aside | 30 seconds |
| Statistics | Cache-Aside | 5 minutes |
| User sessions (future) | Write-Through | Token lifetime |
| Configuration | Read-Through | Application lifetime |

## Key Naming Convention

```
athena:{module}:{entity}:{identifier}
```

Examples:
- `athena:market:odds:match-123`
- `athena:stats:team:team-456`

---

# 12. Logging Strategy

## Approach

Structured JSON logging with automatic correlation. Every log entry includes a correlation ID that ties it to the originating HTTP request.

## Implementation

The `LoggerService` wraps a structured logger (pino) and automatically injects context from the current request scope.

### Log Structure

```json
{
  "level": "info",
  "timestamp": "2026-07-23T10:30:00.000Z",
  "correlationId": "abc-123-def",
  "context": "AuthService",
  "message": "User authenticated successfully",
  "metadata": {
    "userId": "user-uuid",
    "method": "POST",
    "path": "/auth/login",
    "duration": 45
  }
}
```

### Log Levels

| Level | Usage |
|-------|-------|
| `error` | Unexpected failures requiring investigation |
| `warn` | Recoverable issues, degraded behavior |
| `info` | Business events, request lifecycle |
| `debug` | Detailed diagnostic information (dev only) |

### Correlation ID Propagation

The `CorrelationIdInterceptor` generates a UUID for each incoming request and stores it in the `AsyncLocalStorage` context. All downstream services access the correlation ID from storage without explicit parameter passing.

```typescript
// correlation-id.interceptor.ts
@Injectable()
export class CorrelationIdInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();
    const correlationId = request.headers['x-correlation-id'] || randomUUID();
    request.correlationId = correlationId;

    return asyncLocalStorage.run({ correlationId }, () => {
      return next.handle().pipe(
        tap(() => {
          const response = context.switchToHttp().getResponse();
          response.setHeader('X-Correlation-Id', correlationId);
        }),
      );
    });
  }
}
```

### What Gets Logged

| Event | Level | Details |
|-------|-------|---------|
| Request received | info | Method, path, user agent |
| Request completed | info | Status, duration |
| Authentication success | info | User ID |
| Authentication failure | warn | Email (no password), reason |
| Validation failure | warn | Fields, constraints |
| Unexpected error | error | Stack trace, context |
| Startup | info | Config loaded, connections established |
| Health check | debug | Dependency statuses |

---

# 13. Validation Strategy

## Approach

Request validation uses `class-validator` and `class-transformer` through a global NestJS `ValidationPipe`. Validation occurs before any controller logic executes.

## Global Pipe Configuration

```typescript
// main.ts
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,            // Strip unknown properties
    forbidNonWhitelisted: true, // Reject unknown properties
    transform: true,           // Auto-transform payloads to DTO classes
    transformOptions: {
      enableImplicitConversion: false,
    },
  }),
);
```

## DTO Validation Example

```typescript
// login.dto.ts
export class LoginDto {
  @IsEmail()
  @IsNotEmpty()
  email: string;

  @IsString()
  @MinLength(8)
  @MaxLength(128)
  password: string;
}
```

## Validation Error Response

When validation fails, the global exception filter transforms the error into a standardized response:

```json
{
  "statusCode": 400,
  "error": "Validation Error",
  "message": "Request validation failed",
  "details": [
    {
      "field": "email",
      "constraints": ["email must be a valid email address"]
    },
    {
      "field": "password",
      "constraints": ["password must be at least 8 characters"]
    }
  ],
  "correlationId": "abc-123-def",
  "timestamp": "2026-07-23T10:30:00.000Z"
}
```

## Validation Layers

| Layer | Responsibility | Tool |
|-------|---------------|------|
| DTO | Shape, type, format | class-validator |
| Domain | Business rules, invariants | Domain entity methods |
| Database | Constraints, uniqueness | PostgreSQL constraints |

---

# 14. Exception Handling

## Exception Hierarchy

```
BaseException (abstract)
├── DomainException
│   ├── InvalidCredentialsException
│   ├── UserNotFoundException
│   └── TokenExpiredException
├── InfrastructureException
│   ├── DatabaseConnectionException
│   └── CacheConnectionException
└── ApplicationException
    └── ConfigurationException
```

## Exception-to-HTTP Mapping

| Exception | HTTP Status | Error Code |
|-----------|-------------|------------|
| `ValidationError` (class-validator) | 400 | VALIDATION_ERROR |
| `InvalidCredentialsException` | 401 | INVALID_CREDENTIALS |
| `TokenExpiredException` | 401 | TOKEN_EXPIRED |
| `UnauthorizedException` (no token) | 401 | UNAUTHORIZED |
| `NotFoundException` | 404 | NOT_FOUND |
| `DomainException` (generic) | 422 | DOMAIN_ERROR |
| `InfrastructureException` | 503 | SERVICE_UNAVAILABLE |
| `Unknown/Unhandled` | 500 | INTERNAL_ERROR |

## Global Exception Filter

```typescript
// http-exception.filter.ts
@Catch()
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost): void {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse();
    const { correlationId } = asyncLocalStorage.getStore();

    const { statusCode, body } = this.mapException(exception, correlationId);

    // Log unexpected errors
    if (statusCode >= 500) {
      this.logger.error(exception, { correlationId });
    }

    response.status(statusCode).json(body);
  }
}
```

## Standardized Error Response

```typescript
// error-response.dto.ts
export interface ErrorResponse {
  statusCode: number;
  error: string;
  message: string;
  details?: ValidationDetail[];
  correlationId: string;
  timestamp: string;
}
```

## Design Rules

- Domain exceptions never reference HTTP concepts.
- The exception filter is the only component that maps domain errors to HTTP responses.
- Unexpected errors (500) always log the full stack trace.
- Client-facing error messages never expose internal details.
- Every error response includes the correlation ID for traceability.

---

# 15. Health Monitoring

## Endpoints

| Endpoint | Purpose | Auth |
|----------|---------|------|
| `GET /health` | Overall application health | Public |
| `GET /health/ready` | Readiness check (all dependencies up) | Public |

## Health Response

```json
{
  "status": "healthy",
  "timestamp": "2026-07-23T10:30:00.000Z",
  "uptime": 86400,
  "checks": {
    "database": { "status": "healthy", "responseTime": 5 },
    "cache": { "status": "healthy", "responseTime": 2 }
  }
}
```

## Health Check Strategy

| Dependency | Check Method | Timeout |
|------------|-------------|---------|
| PostgreSQL | `SELECT 1` query | 3 seconds |
| Redis | `PING` command | 2 seconds |

## Degraded State

If a non-critical dependency is unavailable, health reports `degraded` instead of `unhealthy`. The application continues operating with reduced capabilities.

```json
{
  "status": "degraded",
  "checks": {
    "database": { "status": "healthy", "responseTime": 5 },
    "cache": { "status": "unhealthy", "error": "Connection refused" }
  }
}
```

---

# 16. Configuration Management

## Approach

Configuration is loaded from environment variables, validated at startup using class-validator decorators, and exposed as strongly-typed injectable services.

## Configuration Schemas

```typescript
// app.config.ts
export class AppConfig {
  @IsString()
  @IsNotEmpty()
  nodeEnv: string;        // NODE_ENV

  @IsNumber()
  port: number;           // APP_PORT (default: 3000)

  @IsString()
  @IsNotEmpty()
  appName: string;        // APP_NAME (default: "athena")
}
```

```typescript
// database.config.ts
export class DatabaseConfig {
  @IsString()
  host: string;           // DB_HOST

  @IsNumber()
  port: number;           // DB_PORT

  @IsString()
  name: string;           // DB_NAME

  @IsString()
  user: string;           // DB_USER

  @IsString()
  password: string;       // DB_PASSWORD

  @IsNumber()
  poolSize: number;       // DB_POOL_SIZE (default: 10)
}
```

```typescript
// auth.config.ts
export class AuthConfig {
  @IsString()
  jwtSecret: string;              // JWT_SECRET

  @IsString()
  jwtRefreshSecret: string;       // JWT_REFRESH_SECRET

  @IsNumber()
  accessTokenExpiresIn: number;   // JWT_ACCESS_EXPIRES (seconds)

  @IsNumber()
  refreshTokenExpiresIn: number;  // JWT_REFRESH_EXPIRES (seconds)
}
```

## Startup Behavior

1. Environment variables are loaded.
2. Configuration classes are instantiated and validated.
3. If any required value is missing or invalid, the application throws `ConfigurationException` and exits.
4. Validated configuration objects are frozen (`Object.freeze`) and registered in the DI container.
5. Configuration values are immutable for the lifetime of the process.

---

# 17. API Documentation

## Technology

- **Tool**: @nestjs/swagger (OpenAPI 3.0)
- **Endpoint**: `GET /api/docs`

## Configuration

- Auto-generated from controllers, DTOs, and decorators.
- Protected endpoints display lock icon indicating authentication requirement.
- Schema examples are provided in DTOs using `@ApiProperty()` decorators.
- Tags group endpoints by module (Auth, Health).

## Documentation Behavior

- Available in all environments (dev, staging, production).
- Does not affect application performance.
- Updates automatically when endpoints change.

---

# 18. Application Bootstrap Sequence

```
main.ts
  │
  ├── 1. Load environment variables
  │
  ├── 2. Create NestJS application
  │
  ├── 3. Validate configuration
  │       └── Exit if invalid
  │
  ├── 4. Connect to PostgreSQL
  │       └── Exit if connection fails
  │
  ├── 5. Connect to Redis
  │       └── Exit if connection fails
  │
  ├── 6. Register global pipes
  │       └── ValidationPipe
  │
  ├── 7. Register global filters
  │       └── HttpExceptionFilter
  │
  ├── 8. Register global interceptors
  │       ├── CorrelationIdInterceptor
  │       └── LoggingInterceptor
  │
  ├── 9. Configure Swagger
  │
  ├── 10. Start HTTP listener
  │
  └── 11. Log startup complete
          └── Port, environment, timestamp
```

## Startup Failure Behavior

If any critical initialization step fails:
1. The error is logged with full context.
2. The application exits with a non-zero code.
3. Docker Compose restart policy handles recovery.

---

# 19. Security Considerations

## Authentication Security

| Concern | Mitigation |
|---------|------------|
| Password storage | bcrypt with configurable salt rounds (default 12) |
| Token exposure | Short-lived access tokens (15 min) |
| Token theft | Refresh tokens have separate secret and longer rotation |
| Brute force | Rate limiting on auth endpoints (future enhancement) |
| Secret leakage | Environment variables only; never in source or logs |

## API Security

| Concern | Mitigation |
|---------|------------|
| Unauthorized access | JWT guard applied globally; explicit `@Public()` opt-out |
| Input injection | Whitelist validation strips unexpected fields |
| Information disclosure | Generic error messages; details only in logs |
| CORS | Configured per environment |
| Payload size | Request body size limits |

## Data Isolation

Every authenticated request carries the user's ID in the JWT payload. Repository queries always include the user context as a filter condition, ensuring no cross-user data access at the data layer.

---

# 20. Extension Points for Future Modules

The Backend Foundation is designed to be consumed by all future Athena modules without modification.

## How Future Modules Integrate

### Adding a New Business Module (e.g., Strategy, Trading)

1. Create module directory under `src/modules/{module-name}/`.
2. Follow the same `domain/`, `application/`, `infrastructure/` structure.
3. Define ports in the domain layer.
4. Implement adapters in the infrastructure layer.
5. Import `DatabaseModule`, `CacheModule`, `LoggerModule` as needed.
6. Apply `@UseGuards(JwtAuthGuard)` or rely on global guard.
7. Use `@CurrentUser()` decorator to access authenticated user context.

### Extending Authentication (RBAC, MFA)

- Add a `Role` entity and `roles` table.
- Create `RolesGuard` that reads roles from the JWT payload.
- Existing `JwtAuthGuard` remains unchanged.

### Adding Event Bus (Cross-Module Communication)

- Create `EventBusModule` in `common/events/`.
- Modules publish domain events through an `EventPort`.
- Subscribers register interest in specific event types.
- The Backend Foundation provides the infrastructure; modules define events.

### Adding Audit Trail

- Create `AuditModule` subscribing to domain events.
- Uses the existing `DatabaseModule` for persistence.
- Uses the existing `LoggerModule` for structured logging.

### Adding WebSocket Support

- Create a WebSocket gateway module.
- Reuse `JwtAuthGuard` for socket authentication.
- Leverage existing `CorrelationId` for request tracing.

## Module Boundary Rules

- Modules communicate through well-defined interfaces (ports), never by importing internals.
- Shared infrastructure lives in `common/` and is imported via NestJS module system.
- Domain entities from one module are never directly referenced by another module.
- If cross-module data is needed, it flows through application-layer DTOs or domain events.

---

# 21. Technology Stack Summary

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Runtime | Node.js 20+ | JavaScript runtime |
| Language | TypeScript (strict) | Type safety |
| Framework | NestJS | Application framework, DI, guards, pipes |
| ORM | Drizzle ORM | Type-safe SQL, schema management |
| Database | PostgreSQL 15+ | Primary persistence |
| Cache | Redis 7+ | Distributed cache |
| Auth | @nestjs/jwt + Passport | JWT token management |
| Hashing | bcrypt | Password hashing |
| Validation | class-validator + class-transformer | DTO validation |
| Logging | pino | Structured JSON logging |
| Docs | @nestjs/swagger | OpenAPI documentation |
| Testing | Jest + Supertest | Unit + E2E tests |
| Container | Docker + Docker Compose | Development and deployment |

---

# 22. Design Decisions Summary

| Decision | Rationale |
|----------|-----------|
| Symbol-based DI tokens | Type-safe port injection; avoids string magic |
| Global JWT guard with @Public() opt-out | Secure by default; explicit public endpoints |
| AsyncLocalStorage for correlation | No parameter drilling; clean service signatures |
| Pino for logging | Fast structured JSON; low overhead |
| Drizzle over Prisma | SQL transparency; lightweight runtime (ADR-005) |
| Separate access/refresh secrets | Compromise of one doesn't compromise the other |
| Frozen configuration objects | Runtime immutability guarantees (FR-009) |
| Repository port per module | Each module owns its persistence contract |
| Global exception filter | Single point of error normalization |
| Domain exceptions without HTTP | Clean separation; filter handles HTTP mapping |

---

# 23. Traceability Matrix

| Requirement | Design Section |
|-------------|---------------|
| FR-001 to FR-006 | §8 Authentication Flow |
| FR-007 to FR-009 | §16 Configuration Management |
| FR-010 to FR-011 | §15 Health Monitoring |
| FR-012 to FR-014 | §12 Logging Strategy |
| FR-015 to FR-016 | §13 Validation Strategy |
| FR-017 to FR-018 | §14 Exception Handling |
| FR-019 to FR-020 | §10 Persistence Strategy, §15 Health Monitoring |
| FR-021 to FR-022 | §11 Cache Strategy, §15 Health Monitoring |
| FR-023 to FR-024 | §17 API Documentation |
| BR-001 to BR-003 | §19 Security (Data Isolation) |
| BR-004 | §12 Logging Strategy (Correlation ID) |
| BR-005 | §16 Configuration Management (Immutability) |
| BR-006 | §19 Security (bcrypt) |
| BR-007 | §8 Authentication Flow, §9 DI (Global Guard) |

---

*End of Technical Design — Backend Foundation Module*
