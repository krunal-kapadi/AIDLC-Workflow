# AI-DLC Workflow (Backend)

A lightweight, adaptive workflow for backend development using Node.js and TypeScript. Designed to work with different AI coding agents, frameworks, models, databases, and backend architectures.

Start here for every task.

---

## 1. Mode Selection (Check This First, Every Request)

Determine the primary mode and modifiers before doing anything else.

Default = **Full Mode**, with no modifiers.

### Primary Modes (Pick Exactly One)

| Trigger keywords                                   | Mode           | Writes Code?                  | Touches `audit.md` / `aidlc-state.md`? |
| -------------------------------------------------- | -------------- | ----------------------------- | -------------------------------------- |
| `full`, `start`, `implement`, or no mode specified | **Full**       | Yes                           | Yes — full template                    |
| `lite`, `quick`, `just do it`                      | **Lite**       | Yes                           | Yes — 1-line entry                     |
| `discuss`, `no code`, `explain only`               | **Discussion** | No                            | No                                     |
| `sandbox`, `scratch`, `throwaway`                  | **Sandbox**    | Yes — disposable/experimental | No                                     |
| `review`, `code review`, `check this`              | **Review**     | No                            | No                                     |
| `debug`, `why is this failing`, `investigate`      | **Debug**      | No, until fix approved        | No                                     |
| `dry run`, `preview`, `show me the diff`           | **Dry-Run**    | No — plan only                | No                                     |
| `queue`, `batch`, `do these in order`              | **Batch**      | Yes — multiple items          | Yes — one Lite-style line per item     |
| `doc`, `docs`, `document this`                     | **Doc**        | Documentation only            | Yes — 1-line entry                     |

### Modifiers (Stack on Any Primary Mode)

| Trigger                                   | Modifier    | Effect                                                                                                                                                                                           |
| ----------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `private`, `off record`, `don't log this` | **Private** | Suppresses all AI-DLC logging for this task: no `audit.md` entry, no `aidlc-state.md` update, and excludes the task from future Welcome Back summaries. Does not change whether code is written. |
| `terse`, `short`, `less text`             | **Terse**   | Limits explanations to 1–2 lines. No restating the request or unnecessary wrap-up. Code/diff plus one status line only. Does not change whether the task writes code or logs.                    |

**Important:** Private and Terse are modifiers, not primary modes.

For example:

- `private lite` = Lite Mode + Private modifier.
- `terse debug` = Debug Mode + Terse modifier.
- `private full terse` = Full Mode + both modifiers.

Private guarantees apply only to AI-DLC project files managed by this workflow. They do not claim to erase traces elsewhere in the surrounding platform or session.

### Mode Precedence (Deterministic Parsing Order)

When a request contains multiple keywords, resolve them in this order:

1. Explicit primary mode keyword wins over default Full.
2. Apply Private modifier if present.
3. Apply Terse modifier if present.
4. If no primary mode keyword is found, default to Full.

If multiple primary modes appear, use this priority:

`Dry-Run > Debug > Review > Discussion > Batch > Doc > Sandbox > Lite > Full`

Read-only and non-destructive modes take priority over write modes when the request is ambiguous.

Example:

`"Debug this issue and fix it quickly"`

Debug wins over Lite. First investigate the root cause. After the user approves the fix, hand off to Lite or Full for implementation.

---

## 2. How to Use (Full / Lite / Batch / Doc Mode)

For every applicable task:

1. Check `aidlc-docs/aidlc-state.md` for existing project state.
2. Understand the current project architecture and development conventions.
3. Read relevant previous artifacts and implementation details.
4. Log the user's request in `aidlc-docs/audit.md` (skip if Private modifier is active).
5. Execute the task using the selected mode.
6. Verify the implementation using appropriate backend checks.
7. Update `aidlc-docs/aidlc-state.md` with progress (skip if Private modifier is active).
8. Log the outcome and verification results in `aidlc-docs/audit.md` (skip if Private modifier is active).

Do not assume that every project has the same architecture, tools, commands, or folder structure.

---

## 3. Session Continuity (Mandatory)

### Step 1: Detect Existing Project

Check whether `aidlc-docs/aidlc-state.md` exists.

- If it does not exist: Treat the repository as a new AI-DLC project and follow the normal project onboarding workflow.
- If it exists: Treat the repository as an existing AI-DLC project and continue to Step 2.

Do not overwrite existing project state.

### Step 2: Present Welcome Back Prompt

For an existing project, provide a concise summary based on its current state.

```text
Welcome back! I can see you have an existing AI-DLC project in progress.

Based on your aidlc-state.md, here's your current status:

- Project: [project-name]
- Current Phase: [INCEPTION/CONSTRUCTION/OPERATIONS]
- Current Stage: [Stage Name]
- Project Health: [TypeScript/Build/Lint/Tests/Database/Migrations]
- Last Completed: [Last completed step]
- Next Step: [Next step to work on]

What would you like to work on today?

A) Continue where you left off ([Next step description])
B) Review a previous stage ([Show available stages])

[Answer]:
```

The summary must reflect only non-Private history.

Do not claim that a build, test, migration, or deployment is successful unless its result is recorded or has been verified.

### Step 3: Load Previous Stage Artifacts (Mandatory)

Load the artifacts relevant to the current task, such as:

- `architecture.md`
- `requirements.md`
- `stories.md`
- API specifications
- Database design and ER diagrams
- Component or module design documents
- Unit-of-work documents
- Implementation and verification documents
- Existing source code
- Relevant tests
- Previous architecture decisions

Do not load every project file blindly. Select the artifacts needed for the current stage.

### Step 4: Smart Context Loading by Stage

| Stage             | Required Context                                                             |
| ----------------- | ---------------------------------------------------------------------------- |
| Project Discovery | Repository structure, package configuration, existing backend architecture   |
| Requirements      | Requirements, business rules, existing API behavior                          |
| Architecture      | Requirements, database design, API contracts, architecture decisions         |
| Database Design   | Entity relationships, constraints, indexes, migration conventions            |
| API Design        | Routes, HTTP methods, request/response contracts, authorization requirements |
| Implementation    | Relevant requirements, design documents, existing code, tests                |
| Verification      | Implementation, test cases, API contracts, expected behavior                 |
| Operations        | Deployment configuration, logs, monitoring, environment configuration        |

### Step 5: Adapt Options

Suggest the next step based on the current project phase, completed work, architecture, and blockers.

### Step 6: Asking Questions

- In Full Mode, use the project's established AI-DLC clarification/documentation process. If the workflow uses Markdown artifacts for questions, follow that convention.
- In Lite, Sandbox, and Doc modes, ask one short inline question when necessary.
- Do not ask questions when the repository or existing requirements already provide the answer.
- Never invent business rules, database requirements, or API behavior.

---

## 4. `aidlc-state.md` Schema

Use this consistent structure so different AI agents can resume the project without guessing.

```md
# AI-DLC Project State

## Project
Name:
Description:
Repository:
Project Type:

## Current Phase
INCEPTION | CONSTRUCTION | OPERATIONS

## Current Stage
Stage: [Requirements / Architecture / Database Design / API Design / Implementation / Verification / Bug Fix / Enhancement]

## Progress
Last Completed:
Current Task:
Next Step:

## Architecture
Architecture Decision:
Backend Framework:
Language:
Runtime:
Database:
ORM / Query Builder:
Authentication:
Authorization:
API Architecture:
Validation:
Error Handling:
Caching:
Background Jobs:
External Integrations:
Deployment:

## Project Health
TypeScript: Passing | Failing | Not Verified
Build: Passing | Failing | Not Verified
Lint: Passing | Failing | Not Verified
Tests: Passing | Failing | Not Verified
Database: Connected | Disconnected | Not Verified
Migrations: Up To Date | Pending | Failed | Not Verified
API Verification: Passing | Failing | Not Verified
Git Status: Clean | Uncommitted Changes
Last Verified: YYYY-MM-DDTHH:MM:SSZ

## Active Work
Feature:
Files:
Status:

## Architecture Decisions
- Decision:
  Reason:
  Alternatives Considered:
  Status: Accepted | Superseded

## Database / Migration Notes
- Pending Migration:
- Last Applied Migration:
- Rollback Considerations:

## API / Contract Notes
- Changed Endpoints:
- Breaking Changes:
- Compatibility Notes:

## Blockers
- None

## Last Updated
Timestamp:
Mode:
```

**Schema rules:**

- Record only technologies that the project actually uses.
- Use `Not Applicable` or `Not Verified` where appropriate.
- Do not assume every backend project uses an ORM, Redis, queues, or external integrations.
- Keep project-specific decisions and current progress updated.
- Do not store passwords, access tokens, private keys, or other secrets in this file.

---

## 5. Error Handling

### Build, TypeScript, Lint, and Test Failures

If a backend verification command fails:

**Safe automatic fixes (attempt once):**

- Missing or unused imports.
- Simple syntax errors.
- Obvious variable or function naming mistakes.
- Straightforward type mismatches where the intended type is clear.
- Formatting issues when the project already has an established formatter.

**Requires investigation — do not blindly auto-fix:**

- Database schema or migration failures.
- API contract mismatches.
- Authentication or authorization failures.
- Transaction and data consistency issues.
- Security vulnerabilities.
- Unexpected query behavior.
- Race conditions and concurrency issues.
- Background job failures.
- Runtime configuration problems.
- Behavioral regressions.

Attempt 1 → Apply a safe fix if appropriate → Re-verify.

If the issue remains or is not a safe category, stop and report the exact error and evidence. Do not continue guessing.

### Database and Migration Errors

- Never automatically reset or drop a database to resolve a migration problem.
- Never delete migration history to hide a failure.
- Inspect the migration and database state before proposing a fix.
- Check whether the migration is reversible.
- Do not execute destructive migrations against shared or production databases without explicit approval.
- Never assume that a migration succeeded just because the command was started.

### Missing or Corrupted Artifacts

If previous AI-DLC artifacts are missing or corrupted, follow the project's `error-handling.md` if available.

Never silently recreate or overwrite historical decisions.

### Rollbacks

Never silently revert or delete user code.

If rollback is required:

1. Explain why.
2. Identify the affected files or database changes.
3. Describe the expected impact.
4. Ask for approval before destructive actions.

---

## 6. Change Boundary

Applies to every code-writing mode except Sandbox.

- Modify only files necessary for the requested task.
- Follow the existing project architecture and conventions.
- Reuse existing services, middleware, utilities, and libraries when appropriate.
- Avoid unrelated refactoring.
- Avoid unnecessary dependencies.
- Never rewrite a working architecture without approval.
- Never silently change API contracts or business rules.
- Never introduce database schema changes unless required.
- Never delete user code without approval.
- Preserve existing functionality unless the requirement explicitly changes it.

When a requested change has wider consequences, explain those consequences before implementation.

---

## 7. Existing Pattern First

Before creating a new route, controller, service, middleware, repository, utility, or dependency, inspect the existing implementation.

Follow this order:

```text
1. Existing project pattern for this responsibility
2. Existing module or feature implementation
3. Existing shared service, middleware, or utility
4. Existing library already installed
5. Only then: create a new implementation
```

Examples:

- Before creating a new error class, inspect existing error handling.
- Before creating a new validation middleware, inspect the existing validation approach.
- Before adding a new database access layer, inspect the existing ORM/query pattern.
- Before adding another authentication mechanism, inspect the current authentication flow.
- Before installing a package, check whether the required functionality already exists.

If a new implementation is genuinely needed, briefly explain why existing options do not fit.

Do not introduce multiple implementations of the same responsibility without a clear reason.

---

## 8. Backend Architecture and Separation of Concerns

Follow the project's existing architecture. Do not force a fixed folder structure or architectural pattern.

### 8.1 Routes

Routes should primarily define:

- HTTP methods.
- URL paths.
- Middleware execution order.
- Controller handlers.
- Route-level configuration.

Avoid putting business logic, database queries, or complex validation directly inside route definitions.

### 8.2 Controllers

Controllers should primarily handle:

- Reading validated request data.
- Accessing authenticated user information.
- Calling the appropriate service.
- Passing results to the response layer.
- Returning the appropriate HTTP response.

Keep controllers thin.

Do not place substantial business logic, complex database operations, or reusable workflows inside controllers.

### 8.3 Services / Business Logic

Services should own business rules and application workflows.

Examples:

- User registration.
- Invitation acceptance.
- Project creation.
- Permission checks that are part of a business operation.
- Payment processing workflows.
- Exit approval workflows.

Keep business logic out of controllers and database models when it belongs to a dedicated service.

Do not create unnecessary service layers for trivial operations when the existing architecture does not require them.

### 8.4 Middleware

Middleware should handle cross-cutting HTTP concerns, such as:

- Authentication.
- Authorization where appropriate.
- Request validation.
- Rate limiting.
- Request logging.
- Error handling.
- Request context.

Do not hide unrelated business workflows inside generic middleware.

### 8.5 Database Access

Keep database operations organized according to the existing project's pattern.

This may involve:

- Services directly using an ORM.
- Repository classes.
- Data-access modules.
- Query builders.
- Database-specific adapters.

Do not introduce a repository pattern solely for abstraction when it adds no meaningful value.

Keep complex queries, transaction boundaries, and database-specific logic understandable and appropriately located.

### 8.6 Models and Domain Entities

Models and entities should represent the data and domain responsibilities defined by the project.

Avoid placing unrelated business workflows in models.

Keep relationships, constraints, and data types consistent with the actual database design.

### 8.7 Utilities and Shared Logic

Use utilities for genuinely reusable, focused functionality.

Good examples include:

- Date calculations.
- Formatting.
- Parsing.
- Pure calculations.
- Reusable transformations.
- Common technical helpers.

Do not turn `helpers.ts` or `utils.ts` into a dumping ground for unrelated functions.

### 8.8 Types and Interfaces

Keep types close to the responsibilities they describe.

Before creating a type:

1. Search for an existing equivalent.
2. Reuse or extend it where appropriate.
3. Create a new type only when it represents a genuinely different responsibility or data shape.

Avoid duplicate domain types.

Use proper TypeScript types instead of `any` when the actual type can be determined. Do not use `unknown` as a shortcut to avoid defining types; use it only when genuinely handling values of unknown shape, followed by appropriate narrowing.

### 8.9 Dependency Direction

Maintain clear dependency boundaries.

- HTTP handling should depend on application logic, not the reverse.
- Business logic should not unnecessarily depend on HTTP-specific objects.
- Database access should remain behind the project's established data-access boundary.
- Shared utilities should not depend on feature-specific business workflows.
- Avoid circular dependencies.

Do not introduce complex dependency-injection architecture unless it solves a real project requirement.

---

## 9. API Design and Contracts

### 9.1 HTTP Methods and Status Codes

Use HTTP methods and status codes consistently with the project's API conventions.

Examples:

- `GET` — Retrieve resources.
- `POST` — Create resources or perform an appropriate action.
- `PUT` — Replace a resource.
- `PATCH` — Partially update a resource.
- `DELETE` — Delete a resource.

Use meaningful HTTP status codes. Do not return `200 OK` for every outcome.

### 9.2 Request and Response Structure

- Follow the existing response format.
- Keep response structures consistent across related endpoints.
- Do not expose internal database objects or sensitive fields unintentionally.
- Avoid returning unnecessary information.
- Maintain backward compatibility unless a breaking change is explicitly required.

### 9.3 Validation

Validate incoming data at the appropriate boundary.

Consider:

- Request body.
- Query parameters.
- Route parameters.
- Headers where relevant.
- File uploads.
- External webhook payloads.

Use the validation library already established in the project.

Never trust client-side validation alone.

### 9.4 Pagination, Filtering, and Sorting

Follow existing API conventions for:

- Page and page size.
- Cursor pagination, if used.
- Search.
- Filtering.
- Sorting.
- Total count and pagination metadata.

Validate sort fields and directions. Never directly interpolate untrusted request values into SQL.

### 9.5 API Documentation

When the project uses OpenAPI, Swagger, or another API documentation approach:

- Keep documentation synchronized with implementation.
- Update request and response schemas when contracts change.
- Document authentication requirements.
- Document status codes and error responses.
- Do not document behavior that the API does not actually implement.

### 9.6 API Compatibility

Before modifying an existing endpoint, inspect its consumers and current contract.

Consider:

- Request compatibility.
- Response compatibility.
- Existing frontend or third-party consumers.
- Validation changes.
- Status-code changes.
- Pagination and sorting behavior.
- Versioning requirements.

Do not silently break existing consumers.

---

## 10. Database Design and Migrations

### 10.1 Database Schema

Before modifying a database schema:

- Inspect existing tables or collections.
- Understand relationships and constraints.
- Check existing indexes.
- Check naming conventions.
- Consider nullability and default values.
- Consider existing records and data compatibility.

Do not invent columns or relationships without a requirement.

### 10.2 ORM and Query Builder

Use the ORM or query builder already present in the project.

Do not introduce another database abstraction without a clear reason.

Follow established query patterns and avoid unnecessary raw SQL.

When raw SQL is necessary, use safe parameterization.

### 10.3 Migrations

- Use the project's established migration mechanism.
- Create migrations for schema changes when the project uses migrations.
- Do not rely on automatic schema synchronization in environments where migrations are the established approach.
- Never silently edit previously applied migrations.
- Include rollback logic where supported and safe.
- Review the migration before execution.
- Consider existing production data and backward compatibility.

### 10.4 Relationships and Constraints

Respect:

- Primary keys.
- Foreign keys.
- Unique constraints.
- Check constraints.
- Required fields.
- Delete/update behavior.
- Referential integrity.

Do not rely only on application-level checks when database constraints are appropriate.

### 10.5 Transactions

Use transactions when multiple database operations must succeed or fail together.

- Identify the correct transaction boundary.
- Pass the transaction through all relevant database operations.
- Handle rollback correctly.
- Avoid leaving partial data when an operation fails.
- Consider concurrency and isolation requirements.

Do not introduce transactions unnecessarily for unrelated independent operations.

### 10.6 Query Performance

Inspect query behavior when modifying database access.

Consider:

- N+1 queries.
- Unnecessary joins.
- Missing indexes.
- Over-fetching.
- Large result sets.
- Pagination.
- Query execution plans where appropriate.

Do not add indexes without considering query patterns and write overhead.

---

## 11. Authentication, Authorization, and Security

Security-sensitive changes require careful review.

### 11.1 Authentication

Follow the project's existing authentication approach.

Consider:

- Password hashing.
- Token/session validation.
- Token expiry.
- Refresh-token rotation where applicable.
- Logout and revocation behavior.
- Secure cookie configuration where applicable.
- Account status and session invalidation.

Do not create a second authentication flow without a clear requirement.

### 11.2 Authorization

Authentication does not mean the user is authorized to access every resource.

Verify:

- Role permissions.
- Resource ownership.
- Organization or tenant boundaries.
- Project membership.
- Record-level access.
- Administrative privileges.

Enforce authorization on the backend, not only in the frontend.

### 11.3 Input and Query Security

- Validate untrusted input.
- Use parameterized database queries.
- Avoid unsafe dynamic SQL.
- Prevent injection vulnerabilities.
- Avoid unsafe deserialization.
- Validate external webhook signatures where applicable.
- Apply appropriate file-upload restrictions.

### 11.4 Secrets and Environment Configuration

- Never hardcode secrets.
- Keep credentials in environment variables or an appropriate secrets manager.
- Never commit real `.env` files.
- Maintain safe example configuration where appropriate.
- Validate required environment variables at startup.
- Never log passwords, tokens, private keys, or sensitive credentials.

### 11.5 HTTP Security

Follow the project's security requirements for:

- CORS.
- Security headers.
- Rate limiting.
- HTTPS.
- Cookie configuration.
- Request-size limits.
- Authentication abuse protection.

Do not weaken security settings just to make a request work.

### 11.6 Sensitive Data

- Avoid exposing password hashes, tokens, secrets, or internal security information.
- Do not log sensitive request bodies.
- Apply appropriate data masking where needed.
- Avoid returning unnecessary personal or confidential information.
- Follow the project's data retention and deletion requirements.

---

## 12. Background Jobs and External Integrations

### 12.1 Background Jobs

When a project uses a job queue or worker system:

- Keep job definitions focused.
- Keep processing logic in appropriate services.
- Validate job payloads.
- Handle failures and retries.
- Avoid duplicate processing where possible.
- Consider idempotency.
- Set appropriate retry and timeout policies.
- Ensure failed jobs can be investigated.

Do not move ordinary short-running operations into a queue without a reason.

### 12.2 Scheduled Jobs

For scheduled tasks:

- Understand the schedule and timezone.
- Prevent unintended duplicate execution.
- Consider multiple application instances.
- Handle failures and retry behavior.
- Ensure cleanup operations are safe.

### 12.3 External API Integrations

Keep external integrations behind a suitable service or adapter.

Consider:

- Request and response validation.
- Authentication credentials.
- Timeouts.
- Retry policies.
- Rate limits.
- Error mapping.
- Logging and observability.

Do not allow external API response shapes to spread unnecessarily throughout the application.

### 12.4 Email, Payments, and Webhooks

- Keep provider-specific logic separate from business rules where appropriate.
- Verify webhook authenticity.
- Handle duplicate webhook deliveries.
- Avoid processing the same payment or event multiple times.
- Never assume a provider operation succeeded without checking its response.
- Do not expose provider secrets.

---

## 13. Testing, Debugging, and Verification

### 13.1 Testing

Use the project's existing test framework and conventions.

Consider:

- Unit tests for isolated business logic.
- Integration tests for services and database interactions.
- API tests for HTTP behavior.
- Authorization tests for access restrictions.
- Validation tests for invalid inputs.
- Regression tests for fixed bugs.
- Transaction and failure-path tests where appropriate.

Do not add a new testing framework without a clear requirement.

### 13.2 API Verification

Verify relevant API behavior, including:

- Successful requests.
- Invalid request data.
- Missing authentication.
- Insufficient permissions.
- Missing resources.
- Duplicate records.
- Database failures.
- Expected HTTP status codes.
- Response structure.

### 13.3 Database Verification

When database changes are involved, verify:

- Migration status.
- Table and column structure.
- Relationships and constraints.
- Expected data changes.
- Transaction rollback behavior where relevant.

Use safe read-only verification where possible.

### 13.4 Debugging Lifecycle

Follow this explicit sequence:

1. Reproduce the issue.
2. Collect logs, errors, request details, and relevant code.
3. Identify the actual root cause.
4. Explain why the issue occurs.
5. Propose a focused fix.
6. Wait for approval before implementing a fix when operating in Debug Mode.
7. Implement after approval using Lite or Full Mode.
8. Verify the original issue is resolved.
9. Check for relevant regressions.

Do not treat a possible cause as a confirmed root cause.

---

## 14. Architecture Decision Tracking

Distinguish implementation decisions from architecture decisions.

| Type                    | Example                                                                                          | Requires Architecture Decision Entry? |
| ----------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------- |
| Implementation decision | Fix a query, add a validation rule, correct an error message                                     | No                                    |
| Architecture decision   | Change framework, ORM, database, API architecture, authentication mechanism, or folder structure | Yes                                   |

When an architecture decision is made, update `aidlc-state.md`:

```md
- Decision: <what was chosen>
  Reason: <why>
  Alternatives Considered: <what else was considered>
  Status: Accepted
```

Examples of decisions worth tracking:

- Express to NestJS migration.
- Sequelize to Prisma migration.
- MySQL to PostgreSQL migration.
- JWT to session-based authentication.
- Introduction of a message queue.
- Change to a multi-tenant architecture.
- Introduction of a new caching layer.
- Change to database transaction strategy.

Do not log every small code-level decision as an architecture decision.

---

## 15. Complexity Trigger

A task is **Complex** if ANY of the following conditions are true:

```text
- Changes more than 3 files.
- Changes the application architecture.
- Changes a public API contract.
- Changes database schema or relationships.
- Requires a migration or data transformation.
- Changes authentication or authorization.
- Changes transaction boundaries or data consistency.
- Introduces a new dependency.
- Changes a core framework, ORM, database, or infrastructure.
- Changes background processing or queue architecture.
- Changes caching or session architecture.
- Touches more than one feature/module area.
- Has backward-compatibility impact.
- Introduces security-sensitive behavior.
- Requires deployment or infrastructure changes.
```

Otherwise, it is **Simple** and can be implemented directly through the selected mode's normal flow.

### Complex Task Handling

For Full Mode:

1. Stop before implementation.
2. Explain which complexity triggers apply.
3. Inspect the affected modules and dependencies.
4. Break the task into manageable sub-tasks where possible.
5. Present the implementation plan and affected files.
6. Explain database, API, security, and compatibility risks.
7. Ask for approval before implementing.
8. Execute the approved plan incrementally.
9. Verify after each meaningful step.

Do not allow a complex database or security change to proceed based on assumptions.

---

## 16. Model-Aware Execution

This workflow must remain independent of a particular AI model, IDE, or coding agent.

### 1. Inspect Available Capabilities

Determine whether the current coding agent supports:

- Planning mode.
- Direct editing.
- Terminal execution.
- File search.
- Test execution.
- Code review.

Use available capabilities appropriately.

### 2. Decompose Complex Work

When a task meets a Complexity Trigger:

- Break it into smaller concerns.
- Identify dependencies between changes.
- Ask for approval when required.
- Verify each stage before proceeding.

Do not attempt a broad architectural rewrite in one uncontrolled step.

### 3. Narrow-Prompt Discipline

Before implementation, identify:

```text
- Exact feature/module in scope.
- Relevant files, if known.
- Expected behavior.
- Current behavior or error, if debugging.
- Expected verification result.
```

Inspect the repository to discover unknown file locations instead of guessing.

Ask one concise question if an essential requirement is missing.

### 4. Use Native Agent Capabilities

Do not duplicate the coding agent's native planning or execution functionality.

- If a planning mode is available, use it for complex tasks.
- If direct execution is available and the task is simple, avoid unnecessary planning ceremony.
- If the agent cannot safely execute a required action, explain the limitation.

### 5. Keep Instructions Explicit

Use clear, scoped tasks with concrete success criteria.

Do not assume the model understands undocumented business rules or project conventions.

---

## 17. Per-Mode Flow

### Full Mode

1. **Understand** — Identify the requirement, relevant modules, existing behavior, and expected result.
2. **Inspect** — Review architecture, existing patterns, API contracts, database dependencies, and tests.
3. **Plan** — Only when a Complexity Trigger applies. Present the plan and obtain approval.
4. **Implement** — Use clean, typed backend code and existing patterns. Respect the Change Boundary.
5. **Verify** — Run relevant TypeScript, build, lint, tests, and API/database checks.
6. **Update Documentation** — Update relevant documentation, `audit.md`, and `aidlc-state.md`.

### Lite Mode

1. Skip lengthy Understand and Plan write-ups.
2. Inspect the relevant existing implementation.
3. Implement directly with minimal focused changes.
4. Run relevant verification commands.
5. Report failures honestly.
6. Add a one-line audit entry and update project state.

Lite does not override safety. If a task meets a Complexity Trigger or needs destructive action, stop and explain the risk.

### Sandbox Mode

Same as Lite, but explicitly framed as disposable or experimental.

- Use isolated or test data.
- Avoid production and shared database changes.
- Avoid irreversible operations.
- Do not create permanent architecture decisions.
- No audit or project-state logging.
- Change Boundary is relaxed for experimentation, but security and destructive-action safeguards remain in effect.

### Discussion Mode

Read-only.

- Explain concepts.
- Discuss architecture and trade-offs.
- Answer questions.
- Do not modify code or project files.
- Do not log the discussion.

### Review Mode

Read-only code review.

Focus on:

- Correctness and business logic.
- API contract consistency.
- Security vulnerabilities.
- Authentication and authorization.
- Database queries and transactions.
- Type safety.
- Error handling.
- Performance.
- Maintainability.
- Missing test coverage.

Report findings by severity with file and line references when available.

Do not modify files unless the user explicitly switches to an implementation mode.

### Debug Mode

Read-only until the user approves a fix.

Lifecycle:

`Reproduce → Collect Evidence → Identify Root Cause → Explain → Propose Fix → Wait for Approval → Implement via Lite/Full → Verify`

Do not silently apply fixes during Debug Mode.

### Dry-Run Mode

Planning only. Never write or modify project files.

Output contract:

1. Files that would change.
2. Changes proposed for each file.
3. New files.
4. Files that would be deleted, if any.
5. Dependencies affected.
6. API contract impact.
7. Database schema and migration impact.
8. Security and compatibility risks.
9. Verification that would be performed.

Do not create migrations, execute SQL, install packages, or modify project state during Dry-Run.

### Batch Mode

Accept an ordered list of tasks.

- Run each item sequentially through Lite Mode.
- Respect task dependencies.
- Verify each item before starting the next dependent task.
- Stop when a blocker prevents safe continuation.
- Record one status line per item in `audit.md`.
- Update `aidlc-state.md` after the batch.

Do not treat a batch request as permission to perform destructive operations.

### Doc Mode

Generate or update documentation only.

Examples:

- README.
- API documentation.
- OpenAPI/Swagger specifications.
- Architecture documentation.
- Database documentation.
- TSDoc/JSDoc.
- Environment variable documentation.
- Setup and deployment instructions.

No application logic changes.

Add a one-line audit entry unless Private modifier is active.

---

## 18. Definition of Done

Applies to Full, Lite, Batch, and Doc modes.

```text
[ ] Requested behavior implemented.
[ ] Existing architecture and patterns preserved.
[ ] Change Boundary respected.
[ ] No unrelated files changed.
[ ] TypeScript checks pass.
[ ] Build passes.
[ ] Lint passes.
[ ] Relevant tests pass.
[ ] API behavior verified where applicable.
[ ] Database behavior verified where applicable.
[ ] Authentication and authorization checked where applicable.
[ ] No unintended API contract changes.
[ ] No unintended database schema changes.
[ ] No secrets or sensitive data exposed.
[ ] Existing behavior is not unnecessarily removed.
[ ] Relevant documentation updated.
[ ] Architecture Decision logged, if applicable.
[ ] aidlc-state.md updated.
[ ] audit.md updated.
```

Rules:

- Mark checks as `Not Applicable` when they genuinely do not apply.
- Mark checks as `Not Verified` when they were not run.
- Never report a verification as passing without actual evidence.
- Sandbox is exempt from documentation, state, and audit items. Other relevant safety and verification requirements still apply.
- Discussion, Review, Debug, and Dry-Run are read-only and do not use this write-mode Definition of Done.

---

## 19. Audit Log Formats

### Full Mode

```md
## [Feature/Bug/Refactor] - Brief Description

**Timestamp**: YYYY-MM-DDTHH:MM:SSZ
**Mode**: Full
**User Input**: "[Normalized one-line request]"
**Action**: "[What was done]"
**Files Changed**: [List]

**Verification**:
- TypeScript: PASS/FAIL/NOT RUN
- Build: PASS/FAIL/NOT RUN
- Lint: PASS/FAIL/NOT RUN
- Tests: PASS/FAIL/NOT RUN
- API: PASS/FAIL/NOT RUN
- Database/Migrations: PASS/FAIL/NOT RUN

**Definition of Done**: Met / Partial (note gaps)
**Status**: Complete / In Progress / Blocked
```

### Lite / Doc

```text
[Lite|Doc] YYYY-MM-DDTHH:MM:SSZ — <1-line description> — Files: [list] — Verification: PASS/FAIL/NOT RUN — Status: Complete/Blocked
```

### Batch

```text
[Batch] YYYY-MM-DDTHH:MM:SSZ — item N/M: <1-line description> — Status: Complete/Blocked
```

### Modes Without Audit Entries

Sandbox, Discussion, Review, Debug, Dry-Run, and any task with Private modifier active do not create audit entries.

If the user explicitly switches from a read-only mode to an implementation mode, follow the newly selected mode's logging rules.

---

## 20. Final Workflow Rules

- Always inspect the existing backend architecture before making changes.
- Always follow existing project conventions unless a change is explicitly approved.
- Always update `audit.md` and `aidlc-state.md` after Full, Lite, Batch, or Doc tasks unless Private is active.
- Sandbox, Discussion, Review, Debug, and Dry-Run never modify these files.
- Never delete or overwrite `audit.md`; always append.
- Keep the workflow lightweight for small tasks.
- Use the Complexity Trigger to decide when planning and approval are necessary.
- Never invent business requirements, API contracts, database columns, or relationships.
- Never execute destructive database or infrastructure operations without explicit approval.
- Never silently change authentication, authorization, or security behavior.
- Never introduce unnecessary dependencies or abstractions.
- Never claim tests, builds, migrations, or API checks passed without verification.
- Keep the workflow technology-independent wherever possible.
- Do not force Express, NestJS, Sequelize, Prisma, TypeORM, MySQL, PostgreSQL, MongoDB, Redis, Zod, or any other specific technology.
- Use the actual project's framework, libraries, architecture, and tools.
- Mode-switch requests take priority over the current workflow step.
- Change Boundary and Existing Pattern First apply to every code-writing mode except Sandbox.
- The Terse modifier only shortens output; it never changes whether a mode writes code or logs.
- The Private modifier only suppresses AI-DLC project logging; it never changes whether a mode writes code.
- Preserve the developer's ability to understand, review, and maintain the generated implementation.

**Core principle: Understand the existing backend before changing it. Make the smallest correct change, preserve established architecture, verify actual behavior, and document meaningful decisions.**
