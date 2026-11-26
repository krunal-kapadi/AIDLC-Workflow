# Backend Separation of Concerns (SoC)

## Purpose

Apply Separation of Concerns (SoC) when creating, modifying, debugging, refactoring, or reviewing Node.js, Express.js, and TypeScript backend code.

The goal is to maintain clear responsibility boundaries between different parts of the backend while avoiding unnecessary abstractions, duplication, over-engineering, and file fragmentation.

SoC is about clear responsibility boundaries, not about creating more files or layers.

These guidelines are intended to be reusable across different backend projects.

**Core Principle:** Understand and respect the existing project's architecture before introducing or changing architectural patterns.

---

## 1. Understand Before Changing

Before implementing any change:

- Inspect the existing project structure and architecture.
- Read the relevant routes, controllers, services, middleware, models, and types.
- Trace the request lifecycle from incoming HTTP request to database operation and response.
- Search for existing implementations before creating new ones.
- Identify which module currently owns the responsibility.
- Understand existing dependencies and conventions.
- Make the smallest appropriate change.

Do not refactor unrelated code merely because it could be architecturally cleaner.

Do not assume that every project follows the same architecture or folder structure.

## 2. Single Responsibility

Each module, class, function, and file should have a clear primary responsibility.

- Keep related operations together when they belong to the same responsibility.
- Avoid combining unrelated business operations in one module.
- Do not interpret Single Responsibility as one function or one class per file.
- Separate responsibilities when they become independently complex, reusable, testable, or likely to change independently.

Do not create additional layers just to satisfy an architectural rule.

## 3. Routes and Controllers

Routes should primarily define HTTP endpoint mappings and connect requests to the appropriate middleware and controller.

Controllers should handle HTTP-specific responsibilities:

- Extract request parameters, query parameters, headers, and body.
- Invoke the appropriate service or application logic.
- Handle HTTP response status and response formatting.
- Pass errors to the established error-handling mechanism.

Avoid placing complex business logic, database queries, or extensive data transformations inside controllers.

Do not create unnecessary controller abstractions for simple endpoints.

## 4. Services and Business Logic

Services should own business operations and domain-specific rules.

Examples include:

- Business validations.
- Workflow decisions.
- Permission-related business rules.
- Calculations and domain operations.
- Coordinating multiple database operations.
- Managing transactions when required.
- Coordinating external service integrations.

Keep business logic independent of HTTP-specific concerns wherever practical.

Services should not depend unnecessarily on Express request or response objects.

Do not move every small operation into a separate service.

Keep closely related business operations together when they share the same responsibility.

## 5. Middleware

Middleware should handle cross-cutting HTTP request concerns, such as:

- Authentication.
- Authorization.
- Request validation integration.
- Logging.
- Rate limiting.
- Request parsing.
- Security-related checks.
- Request context initialization.

Keep middleware focused on its intended responsibility.

Avoid placing feature-specific business workflows inside generic middleware.

Reuse existing middleware when it already provides the required behavior.

Do not duplicate authentication, permission, or validation checks unnecessarily across multiple layers.

## 6. Authentication and Authorization

Keep authentication and authorization conceptually separate.

Authentication determines who is making the request.

Authorization determines whether that identity is allowed to perform the requested operation.

- Reuse the project's existing authentication mechanism.
- Keep token verification and identity extraction in the appropriate authentication layer.
- Keep access-control decisions in the established authorization or policy layer.
- Enforce authorization on the backend, not only in the frontend.
- Do not trust user IDs, roles, organization IDs, or permissions supplied directly by the client without verification.
- Avoid duplicating permission logic across controllers and services.

Business-level authorization should remain close to the relevant business operation when appropriate.

## 7. Request Validation

Validate external input at the application boundary.

Validation may include:

- Request body.
- Route parameters.
- Query parameters.
- Headers when relevant.

Follow the validation library and conventions already established by the project.

If a schema-based validation library is used, reuse existing schemas and validation patterns.

Keep request validation separate from business rules.

Request validation checks whether input has the expected shape and format.

Business validation checks whether an operation is allowed under the application's domain rules.

Do not duplicate identical validation rules across routes, controllers, and services without a clear reason.

Never rely exclusively on frontend validation.

## 8. Database and Data Access

Follow the existing database architecture and ORM conventions.

- Keep database access consistent with existing project patterns.
- Avoid embedding complex database queries in controllers.
- Reuse existing models, repositories, or data-access modules where appropriate.
- Keep database-specific operations within the appropriate data-access boundary.
- Avoid duplicate queries and unnecessary database calls.
- Select only the data required for the operation.
- Consider transaction boundaries when multiple operations must succeed or fail together.
- Handle database errors appropriately.
- Preserve existing relationships and data-integrity rules.

Do not introduce a repository layer if the project does not need one.

Do not introduce a new ORM or database abstraction merely to implement one feature.

## 9. Database Models and Migrations

Keep database models responsible for representing the database structure and its relationships.

- Follow existing model naming and organization conventions.
- Avoid placing unrelated business workflows inside model definitions.
- Keep relationships and constraints consistent with the database design.
- Use migrations for schema changes when the project uses a migration-based workflow.
- Never assume production schema changes can be handled through automatic synchronization.
- Avoid modifying existing migrations that have already been applied in shared environments unless the project explicitly follows a safe migration-editing policy.
- Make schema changes backward-compatible where practical.

Keep database schema changes separate from unrelated application logic.

## 10. API Response Structure

Follow the project's established API response format.

- Maintain consistent response structures.
- Use appropriate HTTP status codes.
- Avoid returning unnecessary internal implementation details.
- Keep response formatting separate from complex business logic.
- Reuse existing response helpers or serializers.
- Maintain consistent pagination and filtering behavior where applicable.

Do not introduce a new response wrapper if the project already has an established response format.

Avoid exposing database entities directly when the API requires a different public response structure.

## 11. Error Handling

Follow the project's centralized error-handling strategy.

- Use existing custom error classes when available.
- Pass asynchronous errors through the established error-handling mechanism.
- Keep HTTP error formatting in the appropriate boundary.
- Handle expected business errors separately from unexpected system errors.
- Avoid duplicating identical error-handling logic.
- Preserve useful error context for debugging.
- Do not expose stack traces, credentials, internal paths, or sensitive implementation details in production responses.
- Do not silently swallow errors.

Do not introduce multiple competing error-handling mechanisms.

## 12. TypeScript and Types

Use TypeScript to make application contracts explicit and maintainable.

- Prefer precise types over broad or unsafe types.
- Avoid `any` when the actual type can be determined.
- Avoid unnecessary type assertions.
- Reuse existing domain and application types.
- Keep types close to the responsibility they describe.
- Use interfaces, type aliases, generics, and utility types where they provide meaningful value.
- Avoid duplicating types that represent the same data structure.
- Keep API request, response, database, and domain types distinct when their responsibilities or shapes differ.

Do not create a separate type file for every small type.

## 13. Utilities and Helpers

Use utilities for pure, reusable operations that do not belong to a specific business workflow.

Examples include:

- Formatting.
- Parsing.
- Date calculations.
- Reusable transformations.
- Common string operations.
- Generic calculations.

Keep feature-specific business logic within the appropriate feature or service.

Do not turn shared utilities into dumping grounds for unrelated functions.

Avoid creating generic helper files merely to move a few lines of code.

## 14. External Services and Integrations

Keep third-party integrations separate from core business logic where appropriate.

Examples include:

- Email providers.
- Payment gateways.
- Cloud storage.
- SMS providers.
- Authentication providers.
- External APIs.
- Monitoring and logging services.

Follow the existing integration pattern.

- Centralize reusable client configuration.
- Keep credentials and secrets outside source code.
- Handle network failures and timeouts appropriately.
- Avoid leaking provider-specific implementation details throughout business logic.
- Make integrations testable where practical.

Do not introduce an abstraction around every external API call when a simple integration is sufficient.

## 15. Background Jobs and Asynchronous Workflows

When the project uses queues or background workers:

- Keep job creation separate from job execution.
- Keep worker responsibilities focused on processing assigned jobs.
- Reuse existing queue configuration and conventions.
- Keep business rules in the appropriate service layer.
- Handle retries and failures according to the job's requirements.
- Avoid unnecessary duplicate job execution.
- Consider idempotency for operations that may be retried.
- Do not move work into background jobs unless asynchronous execution provides a meaningful benefit.

## 16. Configuration and Environment Variables

Keep environment-specific configuration separate from application business logic.

- Follow the existing configuration structure.
- Avoid accessing environment variables throughout unrelated modules.
- Centralize configuration when the project supports it.
- Validate required environment variables during application startup.
- Never hardcode secrets, credentials, or sensitive configuration.
- Avoid exposing server-side environment variables through API responses.

Do not introduce unnecessary configuration abstractions.

## 17. Logging and Monitoring

Keep logging and monitoring concerns separate from business operations.

- Follow the existing logging mechanism.
- Use meaningful log levels.
- Include useful context when appropriate.
- Avoid logging passwords, access tokens, secrets, or sensitive user data.
- Avoid duplicate logs for the same failure across multiple layers.
- Use the existing error-monitoring integration when available.

Do not add excessive logs that make debugging harder.

## 18. Dependency Direction

Maintain sensible dependency boundaries.

- Routes may depend on controllers and middleware.
- Controllers may depend on services.
- Services may depend on data-access modules and integrations.
- Data-access modules may depend on database infrastructure.
- Shared utilities should remain independent of feature-specific workflows when possible.

Avoid circular dependencies.

Do not make business logic unnecessarily dependent on Express or a particular database implementation.

Do not introduce complex dependency injection or abstraction patterns unless they provide meaningful benefits.

Adapt these guidelines to the architecture already used by the project.

## 19. Feature and Module Boundaries

When the project uses feature-based or module-based organization:

- Keep feature-specific routes, controllers, services, types, and related logic within the appropriate feature.
- Promote shared functionality to common modules only when there is a genuine cross-feature need.
- Avoid moving feature-specific logic into global folders merely because it might be reusable later.
- Keep dependencies between features explicit.
- Avoid tightly coupling unrelated modules.

Do not force feature-based organization on projects that use a different reasonable structure.

## 20. Testing and Testability

Keep application responsibilities structured so that they can be tested independently.

- Test business rules independently where practical.
- Test HTTP endpoints at the appropriate integration level.
- Test validation and authorization behavior.
- Cover important error scenarios.
- Reuse existing test utilities and fixtures.
- Avoid unnecessary mocking that hides real application behavior.
- Do not modify unrelated tests simply to make a new implementation pass.

Prioritize meaningful coverage of important business workflows and edge cases.

## 21. Avoid Over-Abstraction

Do not create abstractions solely because responsibilities could theoretically be separated.

Avoid creating:

- Services containing one trivial operation without a meaningful responsibility.
- Repositories that only wrap simple ORM calls without adding value.
- Multiple layers around straightforward operations.
- Generic utilities for unrelated functions.
- Unnecessary interfaces and wrapper classes.
- Duplicate validation or error-handling mechanisms.
- Prematurely generalized modules.

Prefer straightforward code when it is easier to understand and maintain.

Separate responsibilities when doing so improves:

- Understandability.
- Reusability.
- Testability.
- Maintainability.
- Change isolation.
- Dependency management.

## 22. Debugging and Bug Fixes

When fixing a bug:

- Identify the actual source of the behavior.
- Trace the complete request and execution flow.
- Inspect callers and dependencies.
- Identify which layer owns the incorrect behavior.
- Fix the problem at the appropriate source.
- Check for side effects on related features.
- Preserve existing API contracts unless a change is required.
- Add or update tests for the affected behavior when appropriate.

Do not add workarounds in multiple layers when the root cause can be fixed in one appropriate location.

Do not perform unrelated refactoring during bug fixes.

## 23. Refactoring

When refactoring:

- Preserve existing behavior unless explicitly requested otherwise.
- Move one responsibility at a time.
- Keep changes focused and understandable.
- Follow established project conventions.
- Avoid introducing unnecessary dependencies.
- Preserve API contracts and database compatibility.
- Update affected tests.
- Avoid changing unrelated modules.

If the requested functionality can be implemented safely without refactoring, prefer the smaller change.

## 24. Research and Development Tasks

For R&D tasks, do not immediately implement the first possible solution.

First:

- Understand the requirement.
- Inspect the existing architecture.
- Search for existing implementations and patterns.
- Identify the responsibilities involved.
- Evaluate possible implementation approaches.
- Compare complexity, maintainability, performance, and compatibility.
- Identify trade-offs and potential side effects.
- Recommend the simplest appropriate approach.

Do not introduce an architectural pattern merely because it is popular in other projects.

Consider the actual requirements and constraints of the current project.

## 25. AI Agent Implementation Workflow

Before implementing a non-trivial backend change:

1. Read the relevant code completely.
2. Understand the existing project architecture.
3. Trace the affected request and data flow.
4. Identify existing routes, controllers, services, middleware, models, and utilities.
5. Search for reusable implementations.
6. Identify the appropriate responsibility boundary.
7. Decide whether existing modules should be extended or a new module is necessary.
8. Implement the smallest appropriate change.
9. Check for duplicated logic and responsibility leakage.
10. Verify error handling, validation, authorization, and database behavior.
11. Run relevant tests, type checks, and linting when available.
12. Review the final diff for unrelated changes.

Do not create files merely to make the folder structure look cleaner.

Do not modify unrelated files.

Do not assume that a new architectural layer is required for every feature.

## 26. SoC Decision Test

Before adding logic to a module, ask:

- What is this module responsible for?
- Does the new logic belong to that responsibility?
- Is this HTTP handling, business logic, data access, validation, infrastructure, or integration logic?
- Does another existing module already own this responsibility?
- Will adding this logic create unrelated responsibilities?
- Is the logic reused or likely to be reused?
- Would extracting it improve testability or maintainability?
- Would extraction create unnecessary abstraction?

If the logic belongs to the current responsibility and is simple, keep it there.

If it introduces a distinct, complex, reusable, or independently changing responsibility, separate it appropriately.

## 27. Final SoC Check

Before completing any task, verify:

- Each changed module has a clear primary responsibility.
- Controllers do not contain complex business logic.
- Services do not unnecessarily depend on HTTP-specific objects.
- Middleware remains focused on cross-cutting concerns.
- Authentication and authorization are appropriately enforced.
- Request validation follows existing conventions.
- Database operations follow existing data-access patterns.
- Transactions are used where required.
- API responses follow existing conventions.
- Errors are handled consistently.
- TypeScript types are reused appropriately.
- External integrations do not unnecessarily leak into business logic.
- No unnecessary abstraction or dependency was introduced.
- No duplicate business logic was introduced.
- No unrelated refactoring was performed.
- Existing architecture and project conventions are respected.
- Relevant tests and checks have been executed.

The final implementation should be easier to understand, maintain, and extend without introducing unnecessary architectural complexity.

---

**Final Principle**

The purpose of Separation of Concerns is to make backend code easier to understand, test, maintain, and change.

Do not optimize for the number of files, layers, classes, or abstractions.

Optimize for clear responsibilities, appropriate boundaries, and consistency with the existing project architecture.