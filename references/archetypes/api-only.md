# API-Only Archetype

Backend services without a frontend — REST APIs, GraphQL services, microservices, webhook handlers.

## Typical Stack

| Layer | Technology |
|-------|-----------|
| Backend | ASP.NET Core (.NET 10) |
| Database | MSSQL (EF Core + Dapper) |
| Auth | JWT (Bearer tokens) |
| Docs | Swagger / OpenAPI |
| Testing | xUnit + FluentAssertions |
| Deploy | Docker + Fly.io |

## Feature Roadmap

### Sprint 1: Foundation
- Project setup (ASP.NET Core Web API)
- API response envelope (`{ success, data, error, meta }`)
- Error taxonomy and global exception handler
- Database setup (EF Core DbContext, initial migration)
- Health check endpoint
- Swagger/OpenAPI documentation
- Logging setup (Serilog)
- Configuration management (appsettings.json, environment variables)

### Sprint 2: Authentication & Authorization
- JWT token generation and validation
- User registration and login endpoints
- Refresh token rotation
- Role-based authorization (Admin, User, Service)
- API key authentication (for service-to-service)
- Rate limiting per client
- CORS configuration

### Sprint 3: Core Domain
- Primary entity CRUD endpoints
- Input validation (FluentValidation)
- Pagination, sorting, filtering patterns
- Bulk operations
- Soft delete pattern
- Audit trail (CreatedAt, UpdatedAt, CreatedBy)
- Business logic in service layer

### Sprint 4: Data Access
- Repository pattern (EF Core for writes, Dapper for reads)
- Stored procedures for complex queries
- Database indexing strategy
- Query optimization
- Caching layer (Redis or in-memory)
- Database migrations workflow

### Sprint 5: Integration & Events
- Webhook system (outbound)
- Event publishing (domain events)
- Background jobs (Hangfire or built-in)
- File upload/download (Azure Blob or S3)
- Email sending (SMTP or SendGrid)
- Third-party API integration patterns

### Sprint 6: Production Readiness
- Comprehensive test suite (unit + integration)
- API versioning strategy
- Performance testing and benchmarks
- Security audit (OWASP Top 10)
- CI/CD pipeline
- Docker containerization
- Production deployment and monitoring
- API documentation finalization

## Key Patterns

- **Contract-first** — API contracts defined before implementation
- **Stateless** — no server-side sessions, JWT for auth
- **Idempotent** — safe to retry any operation
- **Versioned** — API versioning from day one
- **Observable** — structured logging, health checks, metrics
- **Testable** — dependency injection, interface-based design

## Recommended Primitives
- API_RESPONSE
- ERROR_TAXONOMY
- MINIMAL_CONTROLLER
- HYBRID_REPOSITORY
- GIT_RULES

## Recommended Agents
- api-developer
- sql-agent
- backend code-reviewer

## Recommended Skills
- explain-code
