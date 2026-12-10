# BookCatalog – Software Architecture

## 1. Architecture Overview

BookCatalog is a modular monolithic REST API built using .NET 10.

The architecture is based on:

- Modular Monolith.
- SOLID principles.
- Separation of Concerns.
- Dependency Inversion.
- Encapsulation.
- Explicit module boundaries.
- KISS, DRY and YAGNI principles.

The application runs as a single process and is deployed as a single application.

Business requirements are defined in `docs/Requirements.md`.

## 2. Technology Stack

- .NET 10
- ASP.NET Core Web API
- ASP.NET Core Controllers
- Entity Framework Core 10
- SQLite
- Swagger / Swashbuckle
- Built-in Dependency Injection
- Git
- Beads
- Claude Code

## 3. Solution Structure

```text
src/
├── BookCatalog.Api/
└── Modules/
    ├── BookCatalog.Modules.Books/
    ├── BookCatalog.Modules.Readers/
    └── BookCatalog.Modules.Loans/
```

Each business module must be implemented as a separate .NET project.

The API host acts as the composition root.

## 4. Module Responsibilities

### 4.1 Books Module

Responsible for:

- Book lifecycle management.
- Book creation, retrieval, update and deletion.
- Book search.
- Book-related validation.
- Book persistence.

### 4.2 Readers Module

Responsible for:

- Reader lifecycle management.
- Reader registration, retrieval, update and deletion.
- Reader email uniqueness.
- Reader-related validation.
- Reader persistence.

### 4.3 Loans Module

Responsible for:

- Borrowing books.
- Returning books.
- Loan lifecycle management.
- Book availability.
- Loan history.
- Enforcement of loan-related business rules.
- Loan persistence.

### 4.4 API Host

Responsible for:

- Application startup.
- Module registration.
- Dependency injection composition.
- Middleware configuration.
- Controller discovery.
- Swagger configuration.
- Global exception handling.
- Application configuration.

The API host must not contain business logic.

## 5. Internal Module Architecture

Each module may contain the following directories:

```text
Domain/
Application/
Infrastructure/
Presentation/
Contracts/
```

Directories and abstractions must only be introduced when required.

### 5.1 Domain

Contains:

- Domain entities.
- Value objects.
- Domain invariants.
- Domain-specific exceptions where appropriate.

The Domain layer must not depend on ASP.NET Core, Entity Framework Core or Infrastructure.

Domain entities must protect their invariants and must not expose unrestricted mutation of their internal state.

### 5.2 Application

Contains:

- Application services.
- Use cases.
- Repository interfaces.
- Request and response DTOs.
- Application-level validation.
- Business operation results.

The Application layer coordinates domain behavior and persistence through abstractions.

### 5.3 Infrastructure

Contains:

- Entity Framework Core DbContext.
- Entity configurations.
- Repository implementations.
- Database migrations.
- Persistence-specific transaction management.

Infrastructure implements abstractions defined by the Application layer.

### 5.4 Presentation

Contains:

- ASP.NET Core Controllers.
- HTTP-specific request handling.
- HTTP response mapping.

Controllers must remain thin and delegate business operations to application services.

### 5.5 Contracts

Contains the public interfaces and DTOs exposed to other modules.

Contracts must not expose:

- Domain entities.
- DbContext instances.
- Repository implementations.
- Internal application services.
- Infrastructure details.

## 6. Dependency Rules

Allowed internal dependencies:

- Presentation → Application
- Application → Domain
- Infrastructure → Application
- Infrastructure → Domain

The Domain layer must not depend on other internal layers.

Module registration may reference all internal layers as part of the module composition root.

Allowed module dependencies:

- Loans → Books public contracts
- Loans → Readers public contracts
- API Host → All modules

Books and Readers must not depend on Loans.

Circular dependencies are prohibited.

Direct access to another module's internal services, repositories or DbContext is prohibited.

## 7. Module Registration

Each module must expose an explicit registration entry point.

Example:

```csharp
builder.Services.AddBooksModule(configuration);
builder.Services.AddReadersModule(configuration);
builder.Services.AddLoansModule(configuration);
```

Each module is responsible for registering its internal dependencies.

Controllers defined in module assemblies must be registered for discovery by ASP.NET Core.

Internal module implementations should use the `internal` access modifier where technically appropriate.

## 8. SOLID Principles

### Single Responsibility Principle

Each class must have a clearly defined responsibility.

Controllers, application services, domain entities and repositories must not mix unrelated concerns.

### Open/Closed Principle

Design components to support meaningful extensions without unnecessary modifications to existing behavior.

Do not introduce speculative extension points.

### Liskov Substitution Principle

Implementations must respect the behavioral contracts of their abstractions.

### Interface Segregation Principle

Interfaces must expose only the operations required by their consumers.

### Dependency Inversion Principle

Business logic must depend on abstractions rather than concrete infrastructure implementations.

## 9. Design Patterns

The following patterns may be used where appropriate:

- Repository Pattern.
- Dependency Injection.
- Facade Pattern for module contracts.
- Result Pattern for expected business outcomes.
- Composition Root.
- Factory Pattern.
- Strategy Pattern.

Repositories must be specific to the needs of their respective domains.

Generic repositories and generic service abstractions must not be introduced without explicit approval.

Design patterns must solve actual implementation problems rather than increase architectural complexity.

## 10. Persistence

The application uses a single physical SQLite database.

Each module owns:

- Its database tables.
- Its DbContext.
- Its entity configurations.
- Its migrations.
- Its migration history table.

Module DbContexts:

- BooksDbContext
- ReadersDbContext
- LoansDbContext

Modules must not directly query tables owned by other modules.

Cross-module data access must use public module contracts.

Cross-module foreign key constraints are permitted to enforce database integrity.

The Books and Readers schemas must be migrated before the Loans schema.

Cross-module constraints must be explicitly maintained by migrations, including SQLite table rebuilds.

Database schema changes must use EF Core migrations.

EnsureCreated must not replace migrations.

Local database files must not be committed to Git.

Use asynchronous database APIs where available.

Use AsNoTracking for appropriate read-only operations.

## 11. Data Consistency

Database constraints and transactions must preserve business invariants during concurrent requests.

Required guarantees:

- A book can have only one active loan.
- A reader can have no more than three active loans.
- Reader email addresses are unique, including case-insensitive duplicates.
- A loan cannot reference a nonexistent book or reader.
- Books and readers with loan history cannot be deleted.
- A loan cannot be returned more than once.

Use a filtered unique index for active loans.

Use a normalized email value with a unique database constraint.

Loan creation must acquire an appropriate SQLite write transaction before evaluating the active loan limit.

Returning a loan must use an atomic conditional update or an equivalent concurrency-safe mechanism.

Cross-module existence checks do not replace database-level referential integrity.

Expected database conflicts must be mapped to appropriate application results and HTTP responses.

## 12. API Design

All endpoints must use the `/api` prefix.

### Books

| Method | Endpoint |
|---|---|
| GET | /api/books |
| GET | /api/books/{id} |
| POST | /api/books |
| PUT | /api/books/{id} |
| DELETE | /api/books/{id} |

Book search uses the optional `search` query parameter.

### Readers

| Method | Endpoint |
|---|---|
| GET | /api/readers |
| GET | /api/readers/{id} |
| POST | /api/readers |
| PUT | /api/readers/{id} |
| DELETE | /api/readers/{id} |

### Loans

| Method | Endpoint |
|---|---|
| GET | /api/loans |
| GET | /api/loans/{id} |
| POST | /api/loans |
| POST | /api/loans/{id}/return |
| GET | /api/books/{id}/availability |
| GET | /api/books/{id}/loans |
| GET | /api/readers/{id}/loans |

Loan filtering uses the optional `status` query parameter with the values `active` or `returned`.

The Loans module owns availability and loan history endpoints.

Database entities must not be exposed directly through API endpoints.

Successful creation returns HTTP 201 and a Location header.

Successful updates, deletions and returns return HTTP 204.

Invalid requests return HTTP 400.

Nonexistent resources return HTTP 404.

Business conflicts return HTTP 409.

## 13. Error Handling and Validation

Use ASP.NET Core ProblemDetails for consistent error responses.

Expected business failures should use explicit application results.

Unexpected exceptions must be handled centrally.

Do not expose internal implementation details.

Validate all client-provided input.

Required strings must reject whitespace-only values.

System-generated identifiers and timestamps must not be modifiable by clients.

Case-insensitive comparisons must satisfy the requirements, including non-ASCII text.

Do not rely on SQLite's default NOCASE collation for full Unicode case-insensitive comparison.

## 14. Coding Standards

- Enable nullable reference types.
- Use meaningful names.
- Use async/await where appropriate.
- Propagate CancellationToken.
- Use UTC timestamps.
- Prefer composition over inheritance.
- Avoid unnecessary abstractions.
- Keep methods focused.
- Preserve module boundaries.
- Do not modify unrelated modules.

## 15. Architectural Constraints

The initial implementation must not introduce:

- Microservices.
- Message brokers.
- Event sourcing.
- CQRS frameworks.
- MediatR.
- Generic repositories.
- External databases.
- Distributed transactions.
- Authentication or authorization.
- External system integrations.
- Automated testing frameworks.
- Test projects.

Additional dependencies and architectural changes require explicit developer approval.

## 16. Verification and Definition of Done

Every implementation task must:

- Follow the defined architecture.
- Respect module boundaries.
- Satisfy its acceptance criteria.
- Compile successfully using `dotnet build`.
- Include appropriate manual verification.
- Avoid unrelated changes.
- Document verification results and remaining limitations in Beads.

API behavior should be verified manually through Swagger UI or HTTP requests where applicable.

Compilation alone does not demonstrate functional correctness.

Automated tests are explicitly deferred until the developer approves a dedicated testing phase.

AI agents must not create test projects, automated tests, testing dependencies or automated testing tasks during the initial implementation phase.

Unverified acceptance criteria must not be reported as satisfied.

## 17. Architecture Changes

AI agents must not independently change architectural boundaries or introduce new architectural patterns.

Discovered architectural limitations must be recorded as Beads issues.

Architectural changes require explicit developer approval.