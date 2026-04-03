# Helix Engineering Guidelines for Cursor

## Purpose

This document defines implementation conventions for the Helix React frontend and .NET backend so generated code is consistent, testable, maintainable, and well documented.

## Product/Architecture Context

* Frontend: React + TypeScript
* Backend: ASP.NET Core Web API
* Authentication: ASP.NET Identity + OpenIddict
* Multitenancy: Workspace-based tenancy using Finbuckle.MultiTenant
* Datastores:

  * Identity DB: PostgreSQL
  * Core DB: PostgreSQL
* APIs:

  * Identity API
  * Core Services API
* Messaging:

  * Azure Service Bus for notification orchestration only
* Observability:

  * App Insights for status logs, telemetry, and audit-oriented event capture
* Optional search:

  * Azure AI Search

## Core Engineering Principles

* Prefer simple, explicit code over clever abstractions.
* Optimize for maintainability and testability.
* Keep domain logic out of controllers and UI components.
* Keep authentication separate from authorization.
* Keep workspace tenancy logic in Core Services, not in tokens.
* Favor composition over inheritance.
* Keep infrastructure concerns isolated from domain logic.
* Write code that is easy to mock and unit test.
* All public code should be documented.

---

# Frontend Guidelines (React + TypeScript)

## Frontend Stack and Structure

Use:

* React with TypeScript
* Functional components only
* React hooks
* Context for cross-cutting app state only
* Service layer for API access
* Feature-based folder organization

Recommended structure:

```text
src/
  app/
    router/
    providers/
    layouts/
    store/
  components/
    common/
    forms/
    feedback/
  features/
    auth/
      components/
      hooks/
      services/
      types/
      pages/
    workspaces/
    reporting/
    settings/
    admin/
  contexts/
  hooks/
  services/
    api/
    http/
  types/
  utils/
  constants/
```

## React Best Practices

* Use functional components only.
* Use hooks for stateful behavior.
* Keep components small and focused.
* Separate container/page logic from presentational components.
* Avoid deeply nested prop chains; use context only where justified.
* Do not put API calls directly in UI components unless trivial.
* Prefer custom hooks for reusable view logic.
* Prefer controlled forms for business-critical workflows.
* Use route-level code splitting where reasonable.

## Hooks Guidance

Use hooks for:

* API interaction orchestration
* UI state encapsulation
* form behavior
* workspace selection/context
* auth state access

Rules:

* Keep hooks pure in responsibility.
* One hook should solve one problem.
* Hooks should not contain presentational JSX.
* Avoid hooks that become hidden service locators.
* Name hooks clearly: `useAuth`, `useWorkspace`, `useReportEditor`, etc.

## Context Guidance

Use React Context only for cross-cutting state such as:

* authenticated user
* selected workspace
* theme
* localization
* feature flags

Do not use Context for:

* large server-state caches
* highly volatile form state
* complex business logic

Recommended contexts:

* `AuthContext`
* `WorkspaceContext`
* `ThemeContext`
* `LocalizationContext`
* `FeatureFlagContext`

## Frontend Service Layer

Create service modules for API communication.

Example responsibilities:

* `authService`
* `workspaceService`
* `reportService`
* `settingsService`
* `adminService`

Rules:

* Services handle HTTP calls and DTO mapping.
* Components and hooks should not build raw URLs inline.
* Centralize HTTP client configuration.
* Centralize auth token handling and refresh behavior.
* Prefer typed request/response DTOs.
* Surface domain-friendly errors to hooks/components.

## Frontend Typing Standards

* Avoid `any`.
* Define DTOs, view models, and domain types explicitly.
* Use discriminated unions for UI states where helpful.
* Use enums sparingly; prefer string literal unions unless backend contract requires enums.
* Keep API contract types separate from UI-specific types.

## Frontend Documentation Standards

Use TSDoc comments for:

* exported functions
* exported hooks
* exported types/interfaces
* shared utility methods
* context providers
* service methods

Example:

```ts
/**
 * Retrieves the reports available for a workspace.
 * @param workspaceId The workspace identifier.
 * @returns A promise containing the list of report summaries.
 */
export async function getReports(workspaceId: string): Promise<ReportSummaryDto[]> {
  // ...
}
```

## Frontend Testing

* Unit test hooks, utilities, and service adapters.
* Component tests for key user workflows.
* Prefer testing behavior over implementation details.
* Mock API boundaries, not internal state libraries.
* Critical flows to test:

  * login
  * workspace switching
  * report creation/editing
  * settings changes
  * role-based UI behavior

## Frontend UI/UX Best Practices

* Support internationalization from the start.
* Do not hardcode user-facing strings.
* Theme support should use centralized tokens/variables.
* Keep accessibility in mind:

  * proper labels
  * keyboard navigation
  * semantic HTML
  * visible focus states
* Prefer optimistic UI only when rollback is safe.

---

# Backend Guidelines (.NET)

## Backend Architecture Style

Use a layered architecture with explicit boundaries.

Recommended structure:

```text
src/
  Helix.Identity.Api/
  Helix.Core.Api/
  Helix.Application/
  Helix.Domain/
  Helix.Infrastructure/
  Helix.Contracts/
  Helix.Shared/
  tests/
```

Within each API, use clear separation:

* Controllers: HTTP boundary only
* Application/Services: orchestration and business use cases
* Repositories: persistence abstraction
* Domain entities/value objects: business rules
* Infrastructure: EF Core, messaging, external integrations

## Controllers -> Services -> Repositories (Recommended)

Instead of only `controllers -> repositories`, prefer:

```text
Controllers -> Application Services -> Repositories
```

Why:

* Controllers stay thin
* Business logic does not leak into controllers
* Repositories stay focused on data access
* Easier unit testing and clearer separation of concerns

### Controller responsibilities

* receive HTTP request
* validate route/body/query shape
* call application service
* return typed HTTP response
* no business logic
* no EF Core queries directly

### Application service responsibilities

* coordinate use cases
* enforce authorization/business rules
* map between DTOs and domain objects
* call repositories
* emit integration events when needed

### Repository responsibilities

* persistence only
* querying and saving aggregates/entities
* no HTTP concerns
* no UI concerns
* no cross-cutting orchestration logic

## Suggested Backend Project Layout

```text
Helix.Core.Api/
  Controllers/
  Middleware/
  Filters/
  Configuration/

Helix.Application/
  Interfaces/
  Services/
  Workspaces/
  Reporting/
  Settings/
  Admin/
  Notifications/

Helix.Domain/
  Entities/
  ValueObjects/
  Enums/
  Rules/

Helix.Infrastructure/
  Persistence/
    Configurations/
    Repositories/
    Migrations/
  Messaging/
  Notifications/
  Search/
  Telemetry/
```

## .NET Best Practices

* Use dependency injection throughout.
* Depend on interfaces at boundaries.
* Use async/await end-to-end for I/O.
* Pass `CancellationToken` through async APIs.
* Keep domain entities focused and valid.
* Avoid anemic services full of static helpers.
* Prefer explicit DTOs over exposing EF entities directly.
* Use EF Core fluent configuration, not data annotations for most mapping.
* Keep multi-tenant filtering explicit and testable.
* Use middleware for cross-cutting concerns where appropriate.


## API Design Guidelines

* Use RESTful routes where practical.
* For GET endpoints that return collections, support [OData query parameters](https://www.odata.org/getting-started/basic-tutorial/) for flexible, efficient client-side querying.
  * Enable at least: `$filter`, `$select`, `$orderby`, `$top`, `$skip`.
  * Document supported OData options per endpoint in Swagger/OpenAPI.
  * Example OData usage:
    * `/api/workspaces/{workspaceId}/reports?$filter=status eq 'finalized'&$orderby=createdAt desc&$top=20`
    * `/api/admin/users?$select=id,displayName,email&$filter=role eq 'SuperUser'`
* Version APIs intentionally when needed.
* Return proper status codes.
* Use problem details for errors.
* Do not leak internal exception details.
* Keep request and response contracts stable.

Example route style:

* `/api/workspaces/{workspaceId}/reports`
* `/api/workspaces/{workspaceId}/settings`
* `/api/admin/users`

## Authorization Guidance

* Identity API handles authentication.
* Core API validates JWTs using OpenIddict issuer metadata/JWKS.
* Workspace authorization is enforced in Core API using database-backed membership/role checks.
* Global roles like `SuperUser` may come from identity claims.
* Workspace roles should remain in Core DB.

## Multitenancy Guidance

* Use Finbuckle.MultiTenant for tenant resolution.
* Back tenant resolution with the `Workspace` store.
* Do not rely only on route parameters for security.
* Always validate that the authenticated user belongs to the target workspace.
* Apply workspace boundaries consistently in queries and writes.

## Notifications Guidance

* Notification orchestration should be async through Azure Service Bus.
* Notification logic belongs in Core.
* Keep notification providers behind interfaces.
* Make handlers idempotent where possible.

## Logging / Telemetry Guidance

Use structured logging.

Separate intent clearly:

* App Insights: status logs, request telemetry, exceptions, dependency tracing
* Audit-oriented events: security-sensitive business events, captured in App Insights according to current architecture
* Gainsight: usage/product analytics

Rules:

* Never log secrets.
* Avoid logging PHI unless explicitly approved and protected.
* Prefer identifiers over raw sensitive content.
* Include correlation IDs.
* Log business-significant events at service boundaries.

## Feature Flagging Guidance

* Centralize feature flags behind an abstraction.
* Do not scatter raw flag checks throughout controllers/components.
* Use a feature flag service/provider.
* Flags should support workspace scoping where required.

## Search Guidance

* Search integration should be behind an interface.
* Core domain logic should not depend directly on Azure AI Search.
* Treat search indexing as asynchronous or eventually consistent if introduced.

---

# Documentation Standards

## TypeScript Documentation

All exported members must use TSDoc comments.
Include:

* purpose
* parameter descriptions
* return description
* thrown errors when important

## .NET XML Documentation

All public interfaces, classes, methods, and DTOs should include XML comments.
This includes:

* controllers
* service interfaces
* repository interfaces
* DTOs and request/response models
* public domain types where useful

Example:

```csharp
/// <summary>
/// Creates a pathology report within the specified workspace.
/// </summary>
/// <param name="workspaceId">The workspace identifier.</param>
/// <param name="request">The report creation request.</param>
/// <param name="cancellationToken">The cancellation token.</param>
/// <returns>The created report.</returns>
Task<ReportDto> CreateReportAsync(Guid workspaceId, CreateReportRequest request, CancellationToken cancellationToken);
```

## Swagger / OpenAPI

* Enable XML documentation file generation in each API project.
* Include XML comments in Swagger configuration.
* Document request/response models and common error responses.
* Use examples where helpful for important endpoints.

## Repository Documentation

Document repository interfaces with XML comments explaining:

* what the method returns
* expected filters/scoping
* whether it enforces workspace boundaries or expects caller to pass them
* whether null/not found is possible

---

# Testing Standards

## Backend Testing

Write:

* unit tests for application services
* unit tests for authorization logic
* unit tests for repository query behavior where practical
* integration tests for controllers/endpoints
* integration tests for EF Core persistence and tenant filtering

Recommended test boundaries:

* Controllers: thin endpoint/integration tests
* Services: unit tests with mocked repositories
* Repositories: integration tests against test database

## Frontend Testing

Write:

* unit tests for hooks/services/utils
* component tests for critical workflows
* integration tests for auth and reporting flows where feasible

---

# Code Quality Rules

* Use meaningful names.
* Keep methods short and focused.
* Prefer one public type per file.
* Avoid god services.
* Avoid massive components.
* Avoid hidden side effects.
* Handle null/undefined explicitly.
* Favor immutable DTOs where practical.
* Prefer explicit mapping over magical reflection-based mapping unless already standardized.

---

# Recommended Conventions

## Naming

* Interfaces: `IReportService`, `IWorkspaceRepository`
* Async methods: suffix with `Async`
* DTOs: `CreateReportRequest`, `ReportDto`
* Controllers: resource-oriented names
* Hooks: `useXyz`
* Contexts: `XyzContext`
* Services: `xyzService`

## Dependency Boundaries

* API projects should not reference each other’s infrastructure directly.
* Domain should not depend on Infrastructure.
* Application should depend on abstractions, not implementations.

## Error Handling

* Use centralized exception handling middleware.
* Return consistent problem details responses.
* Create domain-specific exception types only when they add clarity.

## Validation

* Validate input at API boundary.
* Enforce business invariants in application/domain layers.
* Keep validation messages user-friendly where exposed.

---


# Cursor Generation Instructions

When generating code for Helix, always follow these rules:

1. Use the project architecture and folder structure from this document.
2. Prefer Controllers -> Services -> Repositories, not Controllers -> DbContext directly.
3. Use React hooks, contexts, and typed service modules.
4. Add TSDoc comments to exported TypeScript members.
5. Add XML documentation comments to public .NET members.
6. Keep controllers thin.
7. Put business logic in application services.
8. Put persistence logic in repositories.
9. Keep authentication in Identity API and workspace authorization in Core API.
10. Keep workspace scoping explicit in methods and queries.
11. Write code suitable for unit testing with interfaces and dependency injection.
12. Use async methods for all I/O.
13. Avoid introducing AI/speech-related code in M1/M2.
14. Use feature-based organization on the frontend.
15. Use structured logging and avoid sensitive data in logs.
16. Generate clean, readable code with comments only where useful and not noisy.
17. When creating APIs, also generate XML-comment-friendly DTOs and Swagger-ready annotations.
18. When creating repository interfaces, document method intent, filters, and workspace scope expectations.
19. **For GET endpoints returning collections, support OData query parameters** (see API Design Guidelines above). Document which OData options are supported per endpoint. Example: `$filter`, `$select`, `$orderby`, `$top`, `$skip`.
20. **When providing these guidelines to an AI, clarify that OData support is required for GET endpoints and that OData query options should be documented and tested.**

---

# Preferred Initial Domain Concepts

Use these as starting concepts unless a specific task says otherwise:

* User
* Workspace
* WorkspaceMember
* Case
* Report
* UserSettings
* ConfigurationEntry
* FeatureFlag
* NotificationRequest

